// KilosTravel - CI/CD pipeline (Jenkins + Docker)
//
// Jenkins job "kilostravel-pipeline" uses "Pipeline script from SCM": Jenkins
// reads this file from GitHub (F1).
//
// Needs on the Jenkins agent (see jenkins/Dockerfile.agent): Docker CLI + access to the Docker daemon, and the
// plugins Pipeline, Docker Pipeline, JUnit, Workspace Cleanup, Email Extension.
//
// Owners (see Trello): Kais = F1-F4, F6, F12, triggers, timeouts/retries,
// coverage, app + DB containers. Stages marked "TODO <name>" belong to a
// teammate and are left for them.

pipeline {
    // Distributed build: the controller has 0 executors, so the run waits for an
    // agent with BOTH labels. One agent runs the whole CI (build/, .venv/ and the
    // reports stay in its workspace); the nested docker agents use reuseNode.
    agent { label 'linux && docker' }

    // Bonus: automatic trigger (poll GitHub every ~5 min + nightly build ~2 a.m.)
    // Multibranch builds start from the folder scan, so only the classic job
    // (no BRANCH_NAME) polls and runs the nightly build.
    triggers {
        pollSCM(env.BRANCH_NAME == null ? 'H/5 * * * *' : '')
        cron(env.BRANCH_NAME == null ? 'H 2 * * *' : '')
    }

    // Bonus: timeouts. A stuck build stops after 30 minutes.
    options {
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
        disableConcurrentBuilds()
    }

    // F5 - "Build with Parameters". Automatic runs (pollSCM, cron) use the
    // defaults, so they never go further than staging.
    parameters {
        choice(name: 'DEPLOY_ENV', choices: ['staging', 'production'],
               description: 'staging: deploy on 8081 only. production: staging first, then 8082 after approval.')
        string(name: 'APP_VERSION', defaultValue: '1.0', trim: true,
               description: 'Version in the image tag <APP_VERSION>.<build number>, format major.minor (e.g. 1.0, 1.1).')
        // Bonus (Kubernetes): docker = containers on 8081/8082 (graded path, default).
        // k8s = same image applied with kubectl in namespaces kilostravel-<env>.
        choice(name: 'DEPLOY_TARGET', choices: ['docker', 'k8s'],
               description: 'docker (default): docker run on 8081/8082. k8s: kubectl apply -k k8s/overlays/<env> (needs the "kubeconfig" credential, see k8s/README.md).')
        // Deployment strategy for production on Kubernetes (Session 7). Staging
        // always uses the rolling update. Ignored when DEPLOY_TARGET=docker.
        choice(name: 'K8S_STRATEGY', choices: ['rolling', 'blue-green'],
               description: 'Production on k8s only. rolling (default): pod by pod, maxUnavailable 0. blue-green: new version on the idle color, smoke test, approval, then the Service switches (rollback = switch back).')
    }

    environment {
        PIP_DISABLE_PIP_VERSION_CHECK = '1'
        PIP_NO_CACHE_DIR = '1'
        COVERAGE_MIN = '70'

        // F5 - parameter values. "?:" gives the defaults on the very first run,
        // before Jenkins has read the parameters block.
        DEPLOY_ENV  = "${params.DEPLOY_ENV ?: 'staging'}"
        DEPLOY_TARGET = "${params.DEPLOY_TARGET ?: 'docker'}"
        K8S_STRATEGY  = "${params.K8S_STRATEGY ?: 'rolling'}"

        // F7 - image name and tag: <version>.<build number>, never "latest".
        // The Docker Hub account is the one in jenkins/.env (DOCKERHUB_USER, also
        // used for the "dockerhub-creds" credential), so the push always goes to
        // the account the token belongs to.
        APP_VERSION = "${params.APP_VERSION ?: '1.0'}"
        IMAGE_REPO  = "${env.DOCKERHUB_USER}/kilostravel-backend"
        IMAGE_TAG   = "${APP_VERSION}.${BUILD_NUMBER}"

        // Bonus (Kubernetes): manifest tools, pinned
        KUSTOMIZE_IMAGE   = 'registry.k8s.io/kustomize/kustomize:v5.4.3'
        KUBECONFORM_IMAGE = 'ghcr.io/yannh/kubeconform:v0.6.7'

        // Bonus: image scanner, pinned (never "latest")
        TRIVY_IMAGE = 'aquasec/trivy:0.76.2'

        // Bonus: secret scan + dependency audit, pinned versions
        GITLEAKS_IMAGE    = 'zricethezav/gitleaks:v8.30.0'
        PIP_AUDIT_VERSION = '2.10.1'
        // Advisories with no fixed version, accepted after review (reasons in
        // docs/CICD_SCOPE.md, "Secret scan and dependency audit"):
        //   PYSEC-2026-4298 python-jose: HS256 only, algorithms restricted at decode
        //   PYSEC-2026-1325 ecdsa: timing attack on ECDSA signing, never used here
        //   CVE-2026-137940 pillow: ImageMath divide/modulo crash, ImageMath never used
        PIP_AUDIT_IGNORE  = '--ignore-vuln PYSEC-2026-4298 --ignore-vuln PYSEC-2026-1325 --ignore-vuln CVE-2026-137940'
    }

    stages {
        // F1 - code, tests, Dockerfile and Jenkinsfile come from Git
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git log -1 --oneline'
                // F5 - refuse a bad version before anything is built
                script {
                    if (!(env.APP_VERSION ==~ /[0-9]+\.[0-9]+/)) {
                        error("APP_VERSION must be major.minor (e.g. 1.0), got '${env.APP_VERSION}'")
                    }
                }
                echo "Parameters: DEPLOY_ENV=${env.DEPLOY_ENV}, APP_VERSION=${env.APP_VERSION} -> image tag ${env.IMAGE_TAG}"
            }
        }

        // Bonus (Kubernetes): render both overlays with kustomize and validate them
        // with kubeconform (strict: unknown or misspelled fields fail). No cluster
        // needed, so it also runs on pull requests. Output: build/k8s-<env>.yaml.
        stage('Validate manifests') {
            steps {
                sh '''
                    mkdir -p build
                    for env in staging production production-blue-green; do
                        docker run --rm --user "$(id -u):$(id -g)" -v "$WORKSPACE":/repo \
                            $KUSTOMIZE_IMAGE build /repo/k8s/overlays/$env > build/k8s-$env.yaml
                        docker run --rm -i $KUBECONFORM_IMAGE -strict -summary - < build/k8s-$env.yaml
                    done
                    # RBAC for Jenkins (applied once by an admin, not by the pipeline)
                    docker run --rm -i $KUBECONFORM_IMAGE -strict -summary - < k8s/rbac/jenkins-deployer.yaml
                '''
            }
        }

        // F2 - install the dependencies in a virtual environment
        stage('Build') {
            agent {
                docker { image 'python:3.11-slim'; reuseNode true; args '-e HOME=/tmp' }
            }
            steps {
                sh '''
                    rm -rf .venv build
                    python -m venv .venv
                    .venv/bin/pip install -r backend/requirements.txt
                    .venv/bin/python -m compileall -q backend/app
                    mkdir -p build/test-results build/coverage build/dist
                    # build output archived by F6: the app source as a versioned archive
                    tar -czf build/dist/kilostravel-backend-${BUILD_NUMBER}.tar.gz \
                        --exclude=__pycache__ --exclude=tests -C backend app requirements.txt
                '''
            }
        }

        // Bonus (Nesrine): secret scan + dependency audit, right after the build,
        // before anything is tested, packaged or pushed.
        stage('Secrets and dependencies') {
            parallel {
                // gitleaks reads the WHOLE Git history: a secret stays in the history
                // even if a later commit removes it, so a new finding makes the build
                // red. Known false positives (examples in the docs) are listed by
                // fingerprint in .gitleaksignore. Findings are redacted in the log.
                stage('Secret scan (gitleaks)') {
                    steps {
                        script {
                            def status = sh(returnStatus: true, script: '''
                                docker run --rm --user "$(id -u):$(id -g)" \
                                    -v "$WORKSPACE":/repo -w /repo \
                                    -e GIT_CONFIG_COUNT=1 -e GIT_CONFIG_KEY_0=safe.directory \
                                    -e GIT_CONFIG_VALUE_0="*" \
                                    $GITLEAKS_IMAGE git --redact --no-banner -v --exit-code 3 . \
                                    > build/gitleaks.log 2>&1
                            ''')
                            sh 'cat build/gitleaks.log'
                            if (status == 3) {
                                error('Secret scan: gitleaks found a secret in the Git history, see build/gitleaks.log')
                            } else if (status != 0) {
                                error("Secret scan: gitleaks itself failed (exit code ${status})")
                            }
                        }
                    }
                }
                // pip-audit checks the exact packages installed in .venv (pip freeze)
                // against the PyPI advisory database. A known vulnerability makes the
                // build yellow, so no image is built; the report is build/pip-audit.log.
                // pip-audit runs from its own venv, so it never ends up in the app's.
                stage('Dependency audit (pip-audit)') {
                    agent {
                        docker { image 'python:3.11-slim'; reuseNode true; args '-e HOME=/tmp' }
                    }
                    steps {
                        script {
                            def status = sh(returnStatus: true, script: '''
                                .venv/bin/pip freeze > build/requirements-frozen.txt
                                python -m venv /tmp/pip-audit
                                /tmp/pip-audit/bin/pip install -q pip-audit==$PIP_AUDIT_VERSION
                                /tmp/pip-audit/bin/pip-audit -r build/requirements-frozen.txt \
                                    --no-deps --disable-pip --progress-spinner off $PIP_AUDIT_IGNORE \
                                    > build/pip-audit.log 2>&1
                            ''')
                            sh 'cat build/pip-audit.log'
                            if (status != 0) {
                                if (readFile('build/pip-audit.log').contains('known vulnerabilit')) {
                                    unstable('Dependency audit: vulnerable packages, see build/pip-audit.log')
                                } else {
                                    error("Dependency audit: pip-audit itself failed (exit code ${status})")
                                }
                            }
                        }
                    }
                }
            }
        }

        // Bonus: code quality. flake8 checks the backend style (rules in
        // backend/.flake8). Findings make the build yellow, so no image is built;
        // the report is archived as build/flake8.log.
        stage('Code quality') {
            agent {
                docker { image 'python:3.11-slim'; reuseNode true; args '-e HOME=/tmp' }
            }
            steps {
                dir('backend') {
                    script {
                        def status = sh(returnStatus: true, script: '''
                            ../.venv/bin/flake8 --count --statistics --tee \
                                --output-file=../build/flake8.log
                        ''')
                        if (status != 0) {
                            unstable('Code quality: flake8 found style problems, see build/flake8.log')
                        }
                    }
                }
            }
        }

        // F3 - unit tests and HTTP tests side by side
        stage('Tests') {
            parallel {
                stage('Unit tests') {
                    agent {
                        docker { image 'python:3.11-slim'; reuseNode true; args '-e HOME=/tmp' }
                    }
                    steps {
                        dir('backend') {
                            script {
                                def status = sh(returnStatus: true, script: '''
                                    COVERAGE_FILE=../build/coverage/.coverage.unit \
                                    ../.venv/bin/pytest -m unit \
                                        --junitxml=../build/test-results/unit.xml \
                                        --cov=app --cov-report=
                                ''')
                                markTestResult('Unit tests', status)
                            }
                        }
                    }
                }
                stage('HTTP tests') {
                    agent {
                        docker { image 'python:3.11-slim'; reuseNode true; args '-e HOME=/tmp' }
                    }
                    steps {
                        script {
                            def status = sh(returnStatus: true, script: 'ci/run_http_tests.sh')
                            markTestResult('HTTP tests', status)
                        }
                    }
                }
            }
        }

        // Bonus: test matrix. Unit + in-process HTTP tests on every Python version the
        // pinned requirements install on, one cell per version, in parallel.
        // Not 3.10: fastapi 0.165.0 needs >= 3.11. Not 3.13: psycopg2-binary 2.9.9 has
        // no 3.13 wheel (checked 25/12 in python:<v>-slim containers).
        // Each cell asks for its own "linux && docker" executor, so Jenkins spreads the cells over the agents
        // (agent-kais, agent-nesrine, agent-amine). Each cell checks out the code in
        // its own workspace and builds its own .venv-py<version>: nothing is shared
        // with the main workspace. Failed tests -> yellow build, as in "Tests".
        // Only agent-kais online: its free executor runs the cells one after the
        // other (the run holds the other one), hence the stage timeout.
        stage('Test matrix') {
            options { timeout(time: 15, unit: 'MINUTES') }
            matrix {
                axes {
                    axis {
                        name 'PYTHON_VERSION'
                        values '3.11', '3.12'
                    }
                }
                agent {
                    docker {
                        image "python:${PYTHON_VERSION}-slim"
                        label 'linux && docker'
                        args '-e HOME=/tmp'
                    }
                }
                stages {
                    stage('Tests on Python') {
                        steps {
                            sh '''
                                python --version
                                rm -rf .venv-py$PYTHON_VERSION build/matrix
                                python -m venv .venv-py$PYTHON_VERSION
                                .venv-py$PYTHON_VERSION/bin/pip install -q --disable-pip-version-check -r backend/requirements.txt
                                mkdir -p build/matrix
                            '''
                            dir('backend') {
                                script {
                                    def status = sh(returnStatus: true, script: '''
                                        RATE_LIMIT_ENABLED=false \
                                        ../.venv-py$PYTHON_VERSION/bin/pytest -m "unit or http" -p no:cacheprovider \
                                            -o junit_suite_name=python-$PYTHON_VERSION \
                                            --junitxml=../build/matrix/python-$PYTHON_VERSION.xml
                                    ''')
                                    markTestResult("Python ${env.PYTHON_VERSION}", status)
                                }
                            }
                        }
                        post {
                            always {
                                junit allowEmptyResults: true, testResults: 'build/matrix/*.xml'
                            }
                            cleanup {
                                cleanWs()
                            }
                        }
                    }
                }
            }
        }

        // Bonus: app + PostgreSQL in their own containers, HTTP tests against them
        stage('HTTP tests vs PostgreSQL') {
            environment {
                CI_TAG = "${env.BUILD_NUMBER}"
                COMPOSE = "docker compose -f ci/docker-compose.ci.yml -p kt-ci-${env.BUILD_NUMBER}"
            }
            steps {
                script {
                    def status = sh(returnStatus: true, script: '''
                        $COMPOSE up --build --abort-on-container-exit --exit-code-from tests
                    ''')
                    sh '''
                        mkdir -p build/test-results
                        docker cp "$($COMPOSE ps -aq tests)":/tmp/results/db.xml build/test-results/db.xml || true
                        $COMPOSE logs app > build/db-tests-app.log 2>&1 || true
                    '''
                    markTestResult('HTTP tests vs PostgreSQL', status)
                }
            }
            post {
                always {
                    sh '''
                        $COMPOSE down -v || true
                        docker image rm "kilostravel-backend:ci-$CI_TAG" || true
                    '''
                }
            }
        }

        // Bonus: coverage report, build turns yellow under 70 %
        stage('Coverage') {
            agent {
                docker { image 'python:3.11-slim'; reuseNode true; args '-e HOME=/tmp' }
            }
            steps {
                dir('backend') {
                    script {
                        sh '''
                            export COVERAGE_FILE=../build/coverage/.coverage
                            ../.venv/bin/coverage combine --keep ../build/coverage/
                            ../.venv/bin/coverage xml -o ../build/coverage/coverage.xml
                            ../.venv/bin/coverage html -d ../build/coverage/html
                        '''
                        def status = sh(returnStatus: true, script: '''
                            COVERAGE_FILE=../build/coverage/.coverage \
                            ../.venv/bin/coverage report --fail-under=$COVERAGE_MIN
                        ''')
                        if (status != 0) {
                            unstable("Coverage is under ${env.COVERAGE_MIN} %")
                        }
                    }
                }
            }
        }

        // ---- Docker stages: only when everything above is green (F4) ----

        stage('Docker image') {
            when { expression { currentBuild.currentResult == 'SUCCESS' } }
            steps {
                // F7 - production stage of backend/Dockerfile, tagged 1.0.<build>
                sh '''
                    case "$IMAGE_REPO" in
                        null/*|/*) echo "DOCKERHUB_USER is not set in jenkins/.env"; exit 1 ;;
                    esac
                    docker build --target production \
                        --label org.opencontainers.image.version="$IMAGE_TAG" \
                        -t "$IMAGE_REPO:$IMAGE_TAG" backend
                    docker image ls "$IMAGE_REPO:$IMAGE_TAG"
                '''
            }
        }

        // Bonus: Trivy scans the image before it is pushed. A CRITICAL
        // vulnerability that already has a fix makes the build red, so the
        // image is never pushed nor deployed. Full report (HIGH + CRITICAL)
        // archived as build/trivy-report.log. Trivy runs in its own container
        // and reads the image through the host Docker socket; its database
        // stays in the "trivy-cache" volume between builds.
        stage('Security scan (Trivy)') {
            when { expression { currentBuild.currentResult == 'SUCCESS' } }
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    sh '''
                        TRIVY="docker run --rm \
                            -v /var/run/docker.sock:/var/run/docker.sock \
                            -v trivy-cache:/root/.cache/ \
                            $TRIVY_IMAGE image --scanners vuln --ignore-unfixed --no-progress"

                        # 1. Report: HIGH and CRITICAL, never fails the build
                        $TRIVY --severity HIGH,CRITICAL "$IMAGE_REPO:$IMAGE_TAG" \
                            | tee build/trivy-report.log

                        # 2. Gate: any fixable CRITICAL stops the pipeline.
                        #    Exit code 3 = vulnerabilities found; any other
                        #    non-zero code is a scan error (also stops it).
                        rc=0
                        $TRIVY --skip-db-update --severity CRITICAL --exit-code 3 \
                            "$IMAGE_REPO:$IMAGE_TAG" > /dev/null || rc=$?
                        if [ "$rc" -eq 3 ]; then
                            echo "Trivy: CRITICAL vulnerabilities in $IMAGE_REPO:$IMAGE_TAG, see build/trivy-report.log"
                            exit 1
                        elif [ "$rc" -ne 0 ]; then
                            echo "Trivy: the scan itself failed (exit code $rc)"
                            exit 1
                        fi
                        echo "Trivy: no fixable CRITICAL vulnerability"

                        # 3. HIGH findings are tracked, not blocking: one summary line
                        high=$(grep -o 'HIGH: [0-9]*' build/trivy-report.log | awk '{s += $2} END {print s + 0}')
                        echo "Trivy: $high fixable HIGH vulnerabilities (listed in build/trivy-report.log, not blocking)"
                    '''
                }
            }
        }

        stage('Push to Docker Hub') {
            when {
                expression { currentBuild.currentResult == 'SUCCESS' }
                expression { isDeployBranch() }
            }
            steps {
                // Bonus (Kais): the push is retried 3 times and cannot hang.
                timeout(time: 10, unit: 'MINUTES') {
                    retry(3) {
                        // F8 - Read & Write token from the "dockerhub-creds" credential.
                        // Single quotes: the shell reads the token, Groovy never puts
                        // it in the command line, and Jenkins masks it in the log.
                        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                          usernameVariable: 'DH_USER',
                                                          passwordVariable: 'DH_TOKEN')]) {
                            sh '''
                                echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                                docker push "$IMAGE_REPO:$IMAGE_TAG"
                            '''
                        }
                    }
                }
            }
            post {
                // Log out even when the push fails, so no token stays on the host.
                // The image is kept: the staging and production stages use it.
                always { sh 'docker logout || true' }
            }
        }

        // F9 - deploy the pushed image on staging (port 8081) and smoke-test it.
        // Runs on the "deploy" agent (agent-kais), so staging and production stay
        // on the same machine. The image is pulled from Docker Hub: the build may
        // have run on another agent, so the local image cannot be assumed.
        // A wrong smoke-test answer makes the run red and stops it.
        stage('Deploy to staging') {
            when {
                beforeAgent true
                expression { currentBuild.currentResult == 'SUCCESS' }
                expression { isDeployBranch() }
                environment name: 'DEPLOY_TARGET', value: 'docker'
            }
            agent { label 'deploy' }
            options { skipDefaultCheckout() }
            steps {
                deployAndSmokeTest('staging', '8081')
            }
        }

        // Bonus (Kubernetes): same image, applied with kubectl. Needs the
        // "kubeconfig" file credential and kubectl on the agent (jenkins/Dockerfile.agent).
        stage('Deploy to staging (Kubernetes)') {
            when {
                beforeAgent true
                expression { currentBuild.currentResult == 'SUCCESS' }
                expression { isDeployBranch() }
                environment name: 'DEPLOY_TARGET', value: 'k8s'
            }
            agent { label 'deploy' }
            options { skipDefaultCheckout() }
            steps {
                checkout scm
                deployToKubernetes('staging')
            }
        }

        // F10 - production on port 8082, only when DEPLOY_ENV = production and a
        // team member approves. "when" is checked before the approval (beforeInput),
        // so a staging run is never asked. The approval is its own stage so the
        // 15 min timeout covers only the wait, not the deployment. Abort, or no
        // answer within 15 minutes: nothing is deployed, the run ends ABORTED and
        // production keeps its previous version.
        stage('Approve production') {
            when {
                beforeInput true
                environment name: 'DEPLOY_ENV', value: 'production'
                expression { currentBuild.currentResult == 'SUCCESS' }
                expression { isDeployBranch() }
            }
            options {
                skipDefaultCheckout()
                timeout(time: 15, unit: 'MINUTES')
            }
            input {
                message "Deploy ${env.IMAGE_REPO}:${env.IMAGE_TAG} to production (port 8082)?"
                ok 'Deploy to production'
                submitter 'kais,nesrine,amine'
            }
            steps {
                echo "Production deployment approved for ${env.IMAGE_REPO}:${env.IMAGE_TAG}"
            }
        }

        // Same image and tag as staging, pulled from Docker Hub, on the "deploy"
        // agent (taken only after the approval). If the smoke test fails, the
        // previous production container is started again.
        stage('Deploy to production') {
            when {
                beforeAgent true
                environment name: 'DEPLOY_ENV', value: 'production'
                environment name: 'DEPLOY_TARGET', value: 'docker'
                expression { currentBuild.currentResult == 'SUCCESS' }
                expression { isDeployBranch() }
            }
            agent { label 'deploy' }
            options { skipDefaultCheckout() }
            steps {
                deployAndSmokeTest('production', '8082')
            }
        }

        stage('Deploy to production (Kubernetes)') {
            when {
                beforeAgent true
                environment name: 'DEPLOY_ENV', value: 'production'
                environment name: 'DEPLOY_TARGET', value: 'k8s'
                expression { currentBuild.currentResult == 'SUCCESS' }
                expression { isDeployBranch() }
            }
            agent { label 'deploy' }
            options { skipDefaultCheckout() }
            steps {
                checkout scm
                script {
                    if (env.K8S_STRATEGY == 'blue-green') {
                        deployBlueGreen()
                    } else {
                        deployToKubernetes('production')
                    }
                }
            }
        }
    }

    post {
        always {
            // F4 - test reports in Jenkins (a failing test makes the build yellow)
            junit allowEmptyResults: true, testResults: 'build/test-results/*.xml'

            // F6 - build output + test reports, fingerprinted
            archiveArtifacts artifacts: 'build/dist/*.tar.gz, build/test-results/*.xml, build/coverage/coverage.xml, build/coverage/html/**, build/*.log',
                             allowEmptyArchive: true,
                             fingerprint: true
        }

        // F11 - e-mail the team through Mailpit, version in the subject
        success  { notifyTeam('SUCCESS');  notifySlack('SUCCESS') }
        unstable { notifyTeam('UNSTABLE'); notifySlack('UNSTABLE') }
        failure  { notifyTeam('FAILURE');  notifySlack('FAILURE') }
        aborted  { notifyTeam('ABORTED');  notifySlack('ABORTED') }

        // F12 - empty workspace after every run (also on failure / abort).
        // "cleanup" runs after every other post condition, so after the e-mails.
        cleanup {
            cleanWs()
        }
    }
}

// pytest exit codes: 0 = all passed, 1 = some tests failed, anything else = the
// tests could not run. Failed tests -> yellow build (UNSTABLE), Docker stages skipped.
def markTestResult(String name, int status) {
    if (status == 1) {
        unstable("${name}: some tests failed")
    } else if (status != 0) {
        error("${name}: tests could not run (exit code ${status})")
    }
}

// F9 / F10 - pull IMAGE_REPO:IMAGE_TAG from Docker Hub, (re)start the container
// "kilostravel-<envName>" on <port>, then smoke-test it. The smoke test runs
// curl inside the container (docker exec): the agent itself is a container, so
// the host port is not reachable from it as localhost. Each answer must be
// EXACTLY the expected JSON, otherwise the stage fails.
def deployAndSmokeTest(String envName, String port) {
    withEnv(["TARGET_ENV=${envName}", "TARGET_PORT=${port}", "CONTAINER=kilostravel-${envName}"]) {
        try {
            timeout(time: 10, unit: 'MINUTES') {
                retry(3) {
                    // Logged in so the pull also works if the repository is private.
                    withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                      usernameVariable: 'DH_USER',
                                                      passwordVariable: 'DH_TOKEN')]) {
                        sh '''
                            echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                            docker pull "$IMAGE_REPO:$IMAGE_TAG"
                        '''
                    }
                }
            }
        } finally {
            sh 'docker logout || true'
        }

        // Keep the previous container (stopped, renamed) until the smoke test passes.
        sh '''
            docker rm -f "$CONTAINER-previous" 2>/dev/null || true
            if docker inspect "$CONTAINER" > /dev/null 2>&1; then
                docker stop "$CONTAINER"
                docker update --restart=no "$CONTAINER"
                docker rename "$CONTAINER" "$CONTAINER-previous"
            fi
        '''

        // A failed "docker run" (port taken, daemon error) is rolled back like a
        // failed smoke test, so production is never left down.
        def runStatus = sh(returnStatus: true, script: '''
            docker run -d --name "$CONTAINER" --restart unless-stopped \
                -p "$TARGET_PORT:8000" \
                -e ENVIRONMENT="$TARGET_ENV" -e DEBUG=false \
                --label org.opencontainers.image.version="$IMAGE_TAG" \
                "$IMAGE_REPO:$IMAGE_TAG"
            docker ps --filter "name=^$CONTAINER\$"
        ''')

        def smokeStatus = runStatus != 0 ? runStatus : sh(returnStatus: true, script: '''
            # Wait for the app (at most 60 s)
            i=0
            until docker exec "$CONTAINER" curl -fs --max-time 2 http://localhost:8000/health > /dev/null 2>&1; do
                i=$((i + 1))
                if [ "$i" -ge 30 ]; then
                    echo "Smoke test FAILED: $CONTAINER did not answer on /health within 60 s"
                    docker logs --tail 50 "$CONTAINER" || true
                    exit 1
                fi
                sleep 2
            done

            # $1 = path, $2 = exact expected body
            check() {
                body=$(docker exec "$CONTAINER" curl -fsS --max-time 5 "http://localhost:8000$1") || {
                    echo "Smoke test FAILED: GET $1 did not answer 200"
                    return 1
                }
                if [ "$body" != "$2" ]; then
                    echo "Smoke test FAILED: GET $1"
                    echo "  expected: $2"
                    echo "  got:      $body"
                    return 1
                fi
                echo "Smoke test OK: GET $1 -> $body"
            }

            if ! { check /health "{\\"status\\":\\"healthy\\",\\"environment\\":\\"$TARGET_ENV\\"}" &&
                   check "/api/v1/baggage/credit?flight_type=international&allowed_kg=23&actual_kg=18" \
                         '{"flight_type":"international","unused_kg":5.0,"credit_kg":7.5}'; }; then
                docker logs --tail 50 "$CONTAINER" || true
                exit 1
            fi
            echo "$TARGET_ENV: $IMAGE_REPO:$IMAGE_TAG is up on port $TARGET_PORT"
        ''')

        if (smokeStatus != 0) {
            // Put the previous version back (if there was one), then fail the run.
            sh '''
                docker rm -f "$CONTAINER" 2>/dev/null || true
                if docker inspect "$CONTAINER-previous" > /dev/null 2>&1; then
                    docker rename "$CONTAINER-previous" "$CONTAINER"
                    docker update --restart unless-stopped "$CONTAINER"
                    docker start "$CONTAINER"
                    echo "Rollback: previous $CONTAINER container started again"
                else
                    echo "Rollback: no previous $CONTAINER container to restore"
                fi
            '''
            error("${runStatus != 0 ? 'docker run' : 'Smoke test'} failed on ${envName}, previous version restored")
        }
        sh 'docker rm -f "$CONTAINER-previous" 2>/dev/null || true'
    }
}

// Bonus (Kubernetes) - apply k8s/overlays/<envName> with the image just pushed,
// wait for the rollout, smoke-test through kubectl port-forward (same two
// checks as F9), and on failure undo the rollout (the old pod keeps serving
// meanwhile: maxUnavailable is 0). The kubeconfig is the "kubeconfig" file
// credential; SECRET_KEY comes from the "kilostravel-secret-key" secret text
// credential and is stored as the Kubernetes Secret, never written in Git.
def deployToKubernetes(String envName) {
    withEnv(["TARGET_ENV=${envName}", "NS=kilostravel-${envName}"]) {
        withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG'),
                         string(credentialsId: 'kilostravel-secret-key', variable: 'APP_SECRET_KEY')]) {
            // Production already on blue-green (Service selector has a color): a
            // rolling update would change deployment/kilostravel, which gets no
            // traffic, and the smoke test would pass on the colored pods.
            def liveColor = sh(returnStdout: true, script: '''
                kubectl -n "$NS" get service kilostravel -o jsonpath='{.spec.selector.color}' 2>/dev/null || true
            ''').trim()
            if (liveColor) {
                error("${envName} is on blue-green (users on ${liveColor}): run with K8S_STRATEGY=blue-green")
            }
            // Copy of the overlay in build/, with the image tag added: the files in Git never change.
            sh '''
                rm -rf build/k8s && mkdir -p build/k8s && cp -r k8s/. build/k8s/
                printf '\\nimages:\\n  - name: kilostravel-backend\\n    newName: %s\\n    newTag: "%s"\\n' \
                    "$IMAGE_REPO" "$IMAGE_TAG" >> build/k8s/overlays/$TARGET_ENV/kustomization.yaml
                kubectl apply -f build/k8s/overlays/$TARGET_ENV/namespace.yaml
                kubectl -n "$NS" create secret generic kilostravel-secret \
                    --from-literal=SECRET_KEY="$APP_SECRET_KEY" --dry-run=client -o yaml \
                    | kubectl apply -f -
            '''
            // change-cause: "kubectl rollout history" shows which build and tag
            // each revision is, instead of <none> (copied to the ReplicaSet).
            def applyStatus = sh(returnStatus: true, script: '''
                kubectl apply -k build/k8s/overlays/$TARGET_ENV
                kubectl -n "$NS" annotate deployment/kilostravel --overwrite \
                    kubernetes.io/change-cause="Jenkins $JOB_NAME #$BUILD_NUMBER: image $IMAGE_TAG"
                kubectl -n "$NS" rollout status deployment/kilostravel --timeout=120s
                kubectl -n "$NS" rollout history deployment/kilostravel
            ''')
            def smokeStatus = applyStatus != 0 ? applyStatus : sh(returnStatus: true, script: '''
                port=$((18000 + $(echo "$NS" | cksum | cut -d' ' -f1) % 1000))
                kubectl -n "$NS" port-forward svc/kilostravel $port:8000 > build/port-forward.log 2>&1 &
                pf=$!
                trap 'kill $pf 2>/dev/null' EXIT
                i=0
                until curl -fs --max-time 2 http://localhost:$port/health > /dev/null 2>&1; do
                    i=$((i + 1))
                    [ "$i" -ge 30 ] && { echo "Smoke test FAILED: no answer on /health within 60 s"; exit 1; }
                    sleep 2
                done
                check() {
                    body=$(curl -fsS --max-time 5 "http://localhost:$port$1") || { echo "Smoke test FAILED: GET $1"; return 1; }
                    if [ "$body" != "$2" ]; then
                        echo "Smoke test FAILED: GET $1"; echo "  expected: $2"; echo "  got:      $body"; return 1
                    fi
                    echo "Smoke test OK: GET $1 -> $body"
                }
                check /health "{\\"status\\":\\"healthy\\",\\"environment\\":\\"$TARGET_ENV\\"}" &&
                check "/api/v1/baggage/credit?flight_type=international&allowed_kg=23&actual_kg=18" \
                      '{"flight_type":"international","unused_kg":5.0,"credit_kg":7.5}'
            ''')
            if (smokeStatus != 0) {
                sh '''
                    kubectl -n "$NS" describe deployment/kilostravel | tail -25 || true
                    kubectl -n "$NS" logs deployment/kilostravel --tail=50 || true
                    if kubectl -n "$NS" rollout undo deployment/kilostravel; then
                        kubectl -n "$NS" rollout status deployment/kilostravel --timeout=120s || true
                        echo "Rollback: kubectl rollout undo done"
                    fi
                '''
                error("Kubernetes deploy or smoke test failed on ${envName}, rollout undone")
            }
            echo "${envName}: ${env.IMAGE_REPO}:${env.IMAGE_TAG} is up in namespace ${env.NS}"
        }
    }
}

// Blue-green on Kubernetes production (Session 7, "Blue-Green as Pipeline
// Stages"; chapter 8, "Blue-Green in Kubernetes"). Two Deployments,
// kilostravel-blue and kilostravel-green; the Service selector (color=...)
// says which one users reach.
//   1. deploy the image on the IDLE color (users still on the live one)
//   2. smoke-test the idle color directly (port-forward to its Deployment)
//   3. a person approves the switch (input)
//   4. patch the Service selector to the idle color, smoke-test through the Service
//   5. that check fails: switch back at once (rollback in seconds)
// The old color keeps running until the next release: rollback by hand =
//   kubectl -n kilostravel-production patch service kilostravel \
//     -p '{"spec":{"selector":{"app":"kilostravel","color":"<old color>"}}}'
// Each color has its own SQLite file (replicas: 1, no shared database), so
// data written after the switch is not in the other color: see docs/report.md.
def deployBlueGreen() {
    withEnv(['TARGET_ENV=production', 'NS=kilostravel-production']) {
        withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG'),
                         string(credentialsId: 'kilostravel-secret-key', variable: 'APP_SECRET_KEY')]) {
            // Live color = the Service selector.
            def live = sh(returnStdout: true, script: '''
                kubectl -n "$NS" get service kilostravel -o jsonpath='{.spec.selector.color}' 2>/dev/null || true
            ''').trim()
            if (!live) {
                // First blue-green run. The selector is only app=kilostravel, so the
                // new blue pods would get users as soon as they are ready, before
                // the approval. First give the rolling Deployment (if any) the
                // color "legacy" and point the Service at it: users stay on the
                // version they have, and blue is reached by nobody until the switch.
                sh '''
                    kubectl -n "$NS" get service kilostravel > /dev/null 2>&1 \
                        || kubectl apply -n "$NS" -f k8s/base/service.yaml
                    if kubectl -n "$NS" get deployment/kilostravel > /dev/null 2>&1; then
                        kubectl -n "$NS" patch deployment/kilostravel \
                            -p '{"spec":{"template":{"metadata":{"labels":{"color":"legacy"}}}}}'
                        kubectl -n "$NS" rollout status deployment/kilostravel --timeout=120s
                    fi
                    kubectl -n "$NS" patch service kilostravel \
                        -p '{"spec":{"selector":{"app":"kilostravel","color":"legacy"}}}'
                '''
                live = 'legacy'
            }
            def idle = (live == 'blue') ? 'green' : 'blue'
            echo "Blue-green: live color = ${live}, deploying ${env.IMAGE_TAG} on ${idle}"

            withEnv(["IDLE=${idle}", "LIVE=${live}"]) {
                sh '''
                    rm -rf build/k8s && mkdir -p build/k8s && cp -r k8s/. build/k8s/
                    BG=build/k8s/overlays/production-blue-green
                    sed -i "s/COLOR/$IDLE/g" $BG/kustomization.yaml
                    printf '\\nimages:\\n  - name: kilostravel-backend\\n    newName: %s\\n    newTag: "%s"\\n' \
                        "$IMAGE_REPO" "$IMAGE_TAG" >> $BG/kustomization.yaml
                    kubectl apply -f build/k8s/overlays/production/namespace.yaml
                    kubectl -n "$NS" create secret generic kilostravel-secret \
                        --from-literal=SECRET_KEY="$APP_SECRET_KEY" --dry-run=client -o yaml \
                        | kubectl apply -f -
                '''
                def deployStatus = sh(returnStatus: true, script: '''
                    kubectl apply -k build/k8s/overlays/production-blue-green
                    kubectl -n "$NS" annotate deployment/kilostravel-$IDLE --overwrite \
                        kubernetes.io/change-cause="Jenkins $JOB_NAME #$BUILD_NUMBER: image $IMAGE_TAG ($IDLE)"
                    kubectl -n "$NS" rollout status deployment/kilostravel-$IDLE --timeout=120s
                ''')
                if (deployStatus != 0 || k8sSmokeTest("deployment/kilostravel-${idle}") != 0) {
                    // Undo the idle color too, so it stays a clean rollback target
                    // (otherwise its spec keeps the bad tag, mid-rollout).
                    sh '''
                        kubectl -n "$NS" logs deployment/kilostravel-$IDLE --tail=50 || true
                        if kubectl -n "$NS" rollout undo deployment/kilostravel-$IDLE; then
                            kubectl -n "$NS" rollout status deployment/kilostravel-$IDLE --timeout=120s || true
                        fi
                    '''
                    error("Blue-green: ${idle} failed its smoke test, users stay on ${live} (no switch)")
                }

                timeout(time: 15, unit: 'MINUTES') {
                    input message: "Smoke test passed on ${idle} (${env.IMAGE_TAG}). Send production users to ${idle}?",
                          ok: "Switch to ${idle}",
                          submitter: 'kais,nesrine,amine'
                }

                sh '''
                    kubectl -n "$NS" patch service kilostravel \
                        -p "{\\"spec\\":{\\"selector\\":{\\"app\\":\\"kilostravel\\",\\"color\\":\\"$IDLE\\"}}}"
                    kubectl -n "$NS" get service kilostravel -o jsonpath='selector: {.spec.selector}{"\\n"}'
                '''
                if (k8sSmokeTest('service/kilostravel') != 0) {
                    sh '''
                        kubectl -n "$NS" patch service kilostravel \
                            -p "{\\"spec\\":{\\"selector\\":{\\"app\\":\\"kilostravel\\",\\"color\\":\\"$LIVE\\"}}}"
                        echo "Rollback: Service switched back to $LIVE"
                    '''
                    error("Blue-green: smoke test through the Service failed after the switch, switched back")
                }
                echo "production: users now on ${idle} (${env.IMAGE_REPO}:${env.IMAGE_TAG}); ${live} kept for a fast rollback"
            }
        }
    }
}

// Same two checks as F9, through kubectl port-forward to <target> (a Service
// or a Deployment) in namespace $NS. Returns the exit status (0 = passed).
def k8sSmokeTest(String target) {
    withEnv(["PF_TARGET=${target}"]) {
        return sh(returnStatus: true, script: '''
            port=$((18000 + $(echo "$NS$PF_TARGET" | cksum | cut -d' ' -f1) % 1000))
            kubectl -n "$NS" port-forward "$PF_TARGET" $port:8000 > build/port-forward.log 2>&1 &
            pf=$!
            trap 'kill $pf 2>/dev/null' EXIT
            i=0
            until curl -fs --max-time 2 http://localhost:$port/health > /dev/null 2>&1; do
                i=$((i + 1))
                [ "$i" -ge 30 ] && { echo "Smoke test FAILED ($PF_TARGET): no answer on /health within 60 s"; exit 1; }
                sleep 2
            done
            check() {
                body=$(curl -fsS --max-time 5 "http://localhost:$port$1") || { echo "Smoke test FAILED: GET $1"; return 1; }
                if [ "$body" != "$2" ]; then
                    echo "Smoke test FAILED: GET $1"; echo "  expected: $2"; echo "  got:      $body"; return 1
                fi
                echo "Smoke test OK ($PF_TARGET): GET $1 -> $body"
            }
            check /health "{\\"status\\":\\"healthy\\",\\"environment\\":\\"$TARGET_ENV\\"}" &&
            check "/api/v1/baggage/credit?flight_type=international&allowed_kg=23&actual_kg=18" \
                  '{"flight_type":"international","unused_kg":5.0,"credit_kg":7.5}'
        ''')
    }
}

// Multibranch + pull requests: branches and PR builds (BRANCH_NAME = "PR-<n>")
// (and "main") run build, tests and scans only. Only the classic single-branch
// job "kilostravel-pipeline" has no BRANCH_NAME: it alone pushes and deploys.
// Both jobs number their builds on their own, so letting both deploy would give
// two different images the same tag.
def isDeployBranch() {
    return env.BRANCH_NAME == null
}

// Slack notification. The webhook is the "slack-webhook" secret credential
// (SLACK_WEBHOOK_URL in jenkins/.env). Not configured = skipped. A Slack
// problem never changes the build result.
def notifySlack(String status) {
    // Multibranch builds (branches, pull requests) never post: no channel noise.
    if (!isDeployBranch()) {
        return
    }
    try {
        def icon = [SUCCESS: ':white_check_mark:', UNSTABLE: ':warning:',
                    FAILURE: ':x:', ABORTED: ':no_entry:'][status] ?: ''
        def text = "${icon} [KilosTravel] ${status} - ${env.IMAGE_TAG} -> ${env.DEPLOY_ENV} (${env.JOB_NAME} #${env.BUILD_NUMBER}) ${env.BUILD_URL}"
        text = text.replace('\\', '').replace('"', "'")
        withCredentials([string(credentialsId: 'slack-webhook', variable: 'SLACK_URL')]) {
            withEnv(["SLACK_TEXT=${text}"]) {
                sh '''
                    case "$SLACK_URL" in
                        https://*) ;;
                        *) echo "Slack: no webhook configured, skipped"; exit 0 ;;
                    esac
                    curl -fsS --max-time 10 -X POST -H 'Content-type: application/json' \
                         --data "{\\"text\\":\\"$SLACK_TEXT\\"}" "$SLACK_URL" > /dev/null
                '''
            }
        }
    } catch (err) {
        echo "Slack notification failed (ignored): ${err.message}"
    }
}

// F11 - HTML e-mail to the team. Mailpit (SMTP set up in jenkins/casc.yaml)
// catches every address, so nothing leaves the CI network.
def notifyTeam(String status) {
    def branch = env.GIT_BRANCH ?: 'n/a'
    def commit = env.GIT_COMMIT ? env.GIT_COMMIT.take(8) : 'n/a'
    emailext(
        to: 'team@kilostravel.local',
        subject: "[KilosTravel] ${status} - version ${env.IMAGE_TAG} (build #${env.BUILD_NUMBER})",
        mimeType: 'text/html',
        body: """
            <h2>KilosTravel pipeline: ${status}</h2>
            <table>
              <tr><td><b>Job</b></td><td>${env.JOB_NAME}</td></tr>
              <tr><td><b>Result</b></td><td>${status}</td></tr>
              <tr><td><b>Version</b></td><td>${env.IMAGE_TAG}</td></tr>
              <tr><td><b>Target</b></td><td>${env.DEPLOY_ENV}</td></tr>
              <tr><td><b>Branch</b></td><td>${branch}</td></tr>
              <tr><td><b>Commit</b></td><td>${commit}</td></tr>
            </table>
            <p><a href="${env.BUILD_URL}">Build #${env.BUILD_NUMBER}</a>
             | <a href="${env.BUILD_URL}testReport/">Test report</a></p>
        """
    )
}
