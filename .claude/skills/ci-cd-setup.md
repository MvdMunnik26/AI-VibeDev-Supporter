# CI/CD Setup Skill

## Purpose
Set up production-ready CI/CD pipelines for automated testing, security scanning, and deployment across multiple platforms. Automate your entire software delivery lifecycle from commit to production.

## When to Use
- Starting a new project that needs automated testing and deployment
- Migrating from manual deployment to automated CI/CD
- Setting up multi-environment deployments (dev, staging, production)
- Implementing automated security scanning and quality checks
- Configuring container builds and deployments
- Setting up blue-green, canary, or rolling deployments
- Automating dependency updates and security patches

## What This Skill Helps With

### 1. GitHub Actions Setup
- Complete workflow configuration
- Matrix builds for multiple environments
- Caching strategies
- Secrets management
- Deployment automation
- Release management

### 2. GitLab CI/CD
- Pipeline configuration
- Multi-stage deployments
- Environment-specific variables
- Manual approval gates
- Container registry integration

### 3. CircleCI
- Workflow orchestration
- Parallel job execution
- Workspace sharing
- Context management
- Orb integration

### 4. Jenkins
- Declarative pipelines
- Scripted pipelines
- Multi-branch pipelines
- Shared libraries
- Plugin integration

### 5. Azure DevOps
- Pipeline templates
- Variable groups
- Service connections
- Deployment gates
- Release pipelines

## Pipeline Stages

### Standard Pipeline Flow
```
┌─────────┐    ┌─────────┐    ┌──────────┐    ┌────────┐    ┌────────┐
│ Trigger │ -> │  Build  │ -> │   Test   │ -> │  Scan  │ -> │ Deploy │
└─────────┘    └─────────┘    └──────────┘    └────────┘    └────────┘
                    │              │               │             │
                    ├─ Compile     ├─ Unit        ├─ SAST       ├─ Dev
                    ├─ Install     ├─ Integration ├─ DAST       ├─ Staging
                    └─ Package     ├─ E2E         ├─ Deps       └─ Prod
                                   └─ Coverage    └─ Quality
```

### 1. Build Stage
- Install dependencies
- Compile code
- Build artifacts
- Create Docker images
- Run linters and formatters

### 2. Test Stage
- Run unit tests
- Execute integration tests
- Run E2E tests
- Generate coverage reports
- Performance testing

### 3. Security Scan Stage
- Static Application Security Testing (SAST)
- Dynamic Application Security Testing (DAST)
- Dependency vulnerability scanning
- Container image scanning
- Secret detection

### 4. Deploy Stage
- Deploy to environments
- Run smoke tests
- Health checks
- Rollback on failure
- Notification on completion

## Complete GitHub Actions Examples

### Example 1: Node.js Full Stack Application

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
  release:
    types: [published]

env:
  NODE_VERSION: '20.x'
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # Build and Test
  build-and-test:
    name: Build and Test
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [18.x, 20.x]

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run type check
        run: npm run type-check

      - name: Run unit tests
        run: npm run test:unit -- --coverage

      - name: Run integration tests
        run: npm run test:integration
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/testdb

      - name: Upload coverage reports
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/coverage-final.json
          flags: unittests
          name: codecov-${{ matrix.node-version }}

      - name: Build application
        run: npm run build

      - name: Upload build artifacts
        uses: actions/upload-artifact@v3
        with:
          name: build-${{ matrix.node-version }}
          path: dist/
          retention-days: 7

  # Security Scanning
  security-scan:
    name: Security Scan
    runs-on: ubuntu-latest
    needs: build-and-test

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run dependency audit
        run: npm audit --audit-level=moderate
        continue-on-error: true

      - name: Run Snyk security scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high

      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-results.sarif'

      - name: Upload Trivy results to GitHub Security
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'

      - name: Run CodeQL analysis
        uses: github/codeql-action/analyze@v2

  # Build Docker Image
  build-docker:
    name: Build Docker Image
    runs-on: ubuntu-latest
    needs: [build-and-test, security-scan]
    if: github.event_name != 'pull_request'

    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix={{branch}}-

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          build-args: |
            NODE_ENV=production
            BUILD_DATE=${{ github.event.head_commit.timestamp }}
            VCS_REF=${{ github.sha }}

  # Deploy to Development
  deploy-dev:
    name: Deploy to Development
    runs-on: ubuntu-latest
    needs: build-docker
    if: github.ref == 'refs/heads/develop'
    environment:
      name: development
      url: https://dev.example.com

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster dev-cluster \
            --service app-service \
            --force-new-deployment \
            --region us-east-1

      - name: Wait for deployment
        run: |
          aws ecs wait services-stable \
            --cluster dev-cluster \
            --services app-service \
            --region us-east-1

      - name: Run smoke tests
        run: |
          curl -f https://dev.example.com/health || exit 1
          curl -f https://dev.example.com/api/status || exit 1

      - name: Notify Slack
        uses: slackapi/slack-github-action@v1
        with:
          webhook-url: ${{ secrets.SLACK_WEBHOOK }}
          payload: |
            {
              "text": "Deployment to Development completed successfully",
              "blocks": [
                {
                  "type": "section",
                  "text": {
                    "type": "mrkdwn",
                    "text": ":rocket: *Deployment to Development*\nCommit: ${{ github.sha }}\nAuthor: ${{ github.actor }}"
                  }
                }
              ]
            }

  # Deploy to Staging
  deploy-staging:
    name: Deploy to Staging
    runs-on: ubuntu-latest
    needs: build-docker
    if: github.ref == 'refs/heads/main'
    environment:
      name: staging
      url: https://staging.example.com

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster staging-cluster \
            --service app-service \
            --force-new-deployment \
            --region us-east-1

      - name: Wait for deployment
        run: |
          aws ecs wait services-stable \
            --cluster staging-cluster \
            --services app-service \
            --region us-east-1

      - name: Run E2E tests
        run: npm run test:e2e
        env:
          BASE_URL: https://staging.example.com
          API_KEY: ${{ secrets.STAGING_API_KEY }}

      - name: Run performance tests
        run: npm run test:performance
        env:
          BASE_URL: https://staging.example.com

  # Deploy to Production
  deploy-production:
    name: Deploy to Production
    runs-on: ubuntu-latest
    needs: [deploy-staging]
    if: github.event_name == 'release'
    environment:
      name: production
      url: https://example.com

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Get current task definition
        id: current-task-def
        run: |
          TASK_DEF=$(aws ecs describe-services \
            --cluster prod-cluster \
            --services app-service \
            --query 'services[0].taskDefinition' \
            --output text)
          echo "task_def=$TASK_DEF" >> $GITHUB_OUTPUT

      - name: Blue-Green Deployment
        run: |
          # Create new task definition with new image
          NEW_TASK_DEF=$(aws ecs register-task-definition \
            --family app-task \
            --container-definitions '[{
              "name": "app",
              "image": "${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.event.release.tag_name }}",
              "memory": 512,
              "cpu": 256
            }]' \
            --query 'taskDefinition.taskDefinitionArn' \
            --output text)

          # Update service with new task definition
          aws ecs update-service \
            --cluster prod-cluster \
            --service app-service \
            --task-definition $NEW_TASK_DEF \
            --desired-count 4 \
            --deployment-configuration "maximumPercent=200,minimumHealthyPercent=100"

      - name: Wait for deployment
        run: |
          aws ecs wait services-stable \
            --cluster prod-cluster \
            --services app-service \
            --region us-east-1

      - name: Health check
        run: |
          for i in {1..5}; do
            if curl -f https://example.com/health; then
              echo "Health check passed"
              exit 0
            fi
            echo "Attempt $i failed, retrying..."
            sleep 10
          done
          echo "Health check failed after 5 attempts"
          exit 1

      - name: Rollback on failure
        if: failure()
        run: |
          aws ecs update-service \
            --cluster prod-cluster \
            --service app-service \
            --task-definition ${{ steps.current-task-def.outputs.task_def }} \
            --force-new-deployment

      - name: Notify team
        if: always()
        uses: slackapi/slack-github-action@v1
        with:
          webhook-url: ${{ secrets.SLACK_WEBHOOK }}
          payload: |
            {
              "text": "Production deployment ${{ job.status }}",
              "blocks": [
                {
                  "type": "section",
                  "text": {
                    "type": "mrkdwn",
                    "text": "${{ job.status == 'success' && ':white_check_mark:' || ':x:' }} *Production Deployment*\nVersion: ${{ github.event.release.tag_name }}\nStatus: ${{ job.status }}"
                  }
                }
              ]
            }
```

### Example 2: Python Django Application

```yaml
# .github/workflows/django-ci-cd.yml
name: Django CI/CD

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  PYTHON_VERSION: '3.11'
  POSTGRES_VERSION: '15'

jobs:
  test:
    name: Test
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: testuser
          POSTGRES_PASSWORD: testpass
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432

      redis:
        image: redis:7-alpine
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 6379:6379

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: ${{ env.PYTHON_VERSION }}
          cache: 'pip'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install -r requirements-dev.txt

      - name: Run migrations
        env:
          DATABASE_URL: postgresql://testuser:testpass@localhost:5432/testdb
          REDIS_URL: redis://localhost:6379/0
        run: |
          python manage.py migrate --no-input

      - name: Run tests with coverage
        env:
          DATABASE_URL: postgresql://testuser:testpass@localhost:5432/testdb
          REDIS_URL: redis://localhost:6379/0
          SECRET_KEY: test-secret-key-for-ci
        run: |
          coverage run --source='.' manage.py test
          coverage report
          coverage xml

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          file: ./coverage.xml
          flags: unittests

      - name: Run linting
        run: |
          flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
          flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics

      - name: Run Black formatter check
        run: black --check .

      - name: Run isort check
        run: isort --check-only .

      - name: Run mypy type checking
        run: mypy .

      - name: Run bandit security check
        run: bandit -r . -f json -o bandit-report.json

      - name: Run safety dependency check
        run: safety check --json

  deploy:
    name: Deploy to Production
    needs: test
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://api.example.com

    steps:
      - uses: actions/checkout@v4

      - name: Deploy to Heroku
        uses: akhileshns/heroku-deploy@v3.12.14
        with:
          heroku_api_key: ${{ secrets.HEROKU_API_KEY }}
          heroku_app_name: ${{ secrets.HEROKU_APP_NAME }}
          heroku_email: ${{ secrets.HEROKU_EMAIL }}

      - name: Run post-deployment tasks
        run: |
          heroku run python manage.py migrate --app ${{ secrets.HEROKU_APP_NAME }}
          heroku run python manage.py collectstatic --noinput --app ${{ secrets.HEROKU_APP_NAME }}
```

### Example 3: React Frontend with Preview Deployments

```yaml
# .github/workflows/frontend-ci-cd.yml
name: Frontend CI/CD

on:
  push:
    branches: [main, develop]
  pull_request:
    types: [opened, synchronize, reopened, closed]

env:
  NODE_VERSION: '20.x'

jobs:
  build-and-test:
    name: Build and Test
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run ESLint
        run: npm run lint

      - name: Run Prettier check
        run: npm run format:check

      - name: Run tests
        run: npm run test -- --coverage --watchAll=false

      - name: Build application
        run: npm run build
        env:
          REACT_APP_API_URL: ${{ secrets.API_URL }}
          REACT_APP_ENV: production

      - name: Run Lighthouse CI
        uses: treosh/lighthouse-ci-action@v10
        with:
          urls: |
            http://localhost:3000
          uploadArtifacts: true
          temporaryPublicStorage: true

  # Preview deployment for PRs
  deploy-preview:
    name: Deploy Preview
    needs: build-and-test
    if: github.event_name == 'pull_request' && github.event.action != 'closed'
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Deploy to Vercel Preview
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          github-comment: true
          alias-domains: |
            pr-${{ github.event.number }}.example.com

  # Remove preview on PR close
  cleanup-preview:
    name: Cleanup Preview
    if: github.event_name == 'pull_request' && github.event.action == 'closed'
    runs-on: ubuntu-latest

    steps:
      - name: Remove Vercel Preview
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
          github-comment: false

  # Production deployment
  deploy-production:
    name: Deploy to Production
    needs: build-and-test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://example.com

    steps:
      - uses: actions/checkout@v4

      - name: Deploy to Vercel Production
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
          github-comment: false
```

## GitLab CI/CD Example

```yaml
# .gitlab-ci.yml
stages:
  - build
  - test
  - security
  - deploy-dev
  - deploy-staging
  - deploy-prod

variables:
  DOCKER_DRIVER: overlay2
  DOCKER_TLS_CERTDIR: "/certs"
  NODE_VERSION: "20"
  POSTGRES_DB: testdb
  POSTGRES_USER: testuser
  POSTGRES_PASSWORD: testpass

# Templates
.node_template: &node_template
  image: node:${NODE_VERSION}
  cache:
    key: ${CI_COMMIT_REF_SLUG}
    paths:
      - node_modules/
      - .npm/
  before_script:
    - npm ci --cache .npm --prefer-offline

.docker_template: &docker_template
  image: docker:24
  services:
    - docker:24-dind
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY

# Build stage
build:
  <<: *node_template
  stage: build
  script:
    - npm run build
  artifacts:
    paths:
      - dist/
    expire_in: 1 hour
  only:
    - branches
    - tags

# Test stage
test:unit:
  <<: *node_template
  stage: test
  services:
    - postgres:15
    - redis:7-alpine
  variables:
    DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB}
    REDIS_URL: redis://redis:6379/0
  script:
    - npm run test:unit -- --coverage
  coverage: '/All files[^|]*\|[^|]*\s+([\d\.]+)/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml
  only:
    - branches
    - merge_requests

test:integration:
  <<: *node_template
  stage: test
  services:
    - postgres:15
    - redis:7-alpine
  variables:
    DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB}
    REDIS_URL: redis://redis:6379/0
  script:
    - npm run test:integration
  only:
    - branches
    - merge_requests

test:e2e:
  <<: *node_template
  stage: test
  services:
    - postgres:15
  script:
    - npm run test:e2e
  artifacts:
    when: on_failure
    paths:
      - cypress/screenshots/
      - cypress/videos/
    expire_in: 1 week
  only:
    - main
    - develop

# Security stage
security:sast:
  stage: security
  image: returntocorp/semgrep
  script:
    - semgrep ci
  allow_failure: true
  only:
    - branches
    - merge_requests

security:dependency-scan:
  <<: *node_template
  stage: security
  script:
    - npm audit --audit-level=moderate
  allow_failure: true
  only:
    - branches
    - merge_requests

security:container-scan:
  stage: security
  image:
    name: aquasec/trivy:latest
    entrypoint: [""]
  script:
    - trivy image --exit-code 0 --no-progress --format table $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - trivy image --exit-code 1 --severity CRITICAL --no-progress $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  dependencies:
    - build:docker
  only:
    - main
    - develop

# Docker build
build:docker:
  <<: *docker_template
  stage: build
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker tag $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA $CI_REGISTRY_IMAGE:$CI_COMMIT_REF_SLUG
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_REF_SLUG
  only:
    - main
    - develop

# Deploy to development
deploy:dev:
  stage: deploy-dev
  image: alpine:latest
  before_script:
    - apk add --no-cache curl
  script:
    - |
      curl -X POST $WEBHOOK_DEV \
        -H "Content-Type: application/json" \
        -d "{\"image\": \"$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA\", \"environment\": \"development\"}"
  environment:
    name: development
    url: https://dev.example.com
    on_stop: stop:dev
  only:
    - develop

stop:dev:
  stage: deploy-dev
  script:
    - echo "Stopping development environment"
  environment:
    name: development
    action: stop
  when: manual
  only:
    - develop

# Deploy to staging
deploy:staging:
  stage: deploy-staging
  image: alpine:latest
  before_script:
    - apk add --no-cache curl
  script:
    - |
      curl -X POST $WEBHOOK_STAGING \
        -H "Content-Type: application/json" \
        -d "{\"image\": \"$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA\", \"environment\": \"staging\"}"
    - sleep 30
    - curl -f https://staging.example.com/health || exit 1
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - main

# Deploy to production
deploy:production:
  stage: deploy-prod
  image: alpine:latest
  before_script:
    - apk add --no-cache curl
  script:
    - |
      curl -X POST $WEBHOOK_PROD \
        -H "Content-Type: application/json" \
        -d "{\"image\": \"$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA\", \"environment\": \"production\", \"strategy\": \"blue-green\"}"
    - sleep 60
    - |
      for i in {1..5}; do
        if curl -f https://example.com/health; then
          echo "Health check passed"
          exit 0
        fi
        echo "Attempt $i failed, retrying..."
        sleep 10
      done
      exit 1
  environment:
    name: production
    url: https://example.com
  when: manual
  only:
    - main
    - tags
```

## CircleCI Example

```yaml
# .circleci/config.yml
version: 2.1

orbs:
  node: circleci/node@5.1
  docker: circleci/docker@2.4
  aws-ecs: circleci/aws-ecs@3.2

executors:
  node-executor:
    docker:
      - image: cimg/node:20.11
    working_directory: ~/project

  node-postgres-executor:
    docker:
      - image: cimg/node:20.11
      - image: cimg/postgres:15.0
        environment:
          POSTGRES_USER: testuser
          POSTGRES_PASSWORD: testpass
          POSTGRES_DB: testdb
      - image: cimg/redis:7.0

commands:
  install-dependencies:
    steps:
      - restore_cache:
          keys:
            - v1-dependencies-{{ checksum "package-lock.json" }}
            - v1-dependencies-
      - run:
          name: Install dependencies
          command: npm ci
      - save_cache:
          paths:
            - node_modules
          key: v1-dependencies-{{ checksum "package-lock.json" }}

jobs:
  # Build and lint
  build-and-lint:
    executor: node-executor
    steps:
      - checkout
      - install-dependencies
      - run:
          name: Run linter
          command: npm run lint
      - run:
          name: Run formatter check
          command: npm run format:check
      - run:
          name: Build application
          command: npm run build
      - persist_to_workspace:
          root: .
          paths:
            - dist
            - node_modules

  # Unit tests
  test-unit:
    executor: node-executor
    steps:
      - checkout
      - attach_workspace:
          at: .
      - run:
          name: Run unit tests
          command: npm run test:unit -- --coverage
      - store_test_results:
          path: test-results
      - store_artifacts:
          path: coverage

  # Integration tests
  test-integration:
    executor: node-postgres-executor
    steps:
      - checkout
      - attach_workspace:
          at: .
      - run:
          name: Wait for PostgreSQL
          command: dockerize -wait tcp://localhost:5432 -timeout 1m
      - run:
          name: Run integration tests
          command: npm run test:integration
          environment:
            DATABASE_URL: postgresql://testuser:testpass@localhost:5432/testdb
            REDIS_URL: redis://localhost:6379/0

  # E2E tests
  test-e2e:
    executor: node-postgres-executor
    resource_class: large
    steps:
      - checkout
      - attach_workspace:
          at: .
      - run:
          name: Install Playwright
          command: npx playwright install --with-deps
      - run:
          name: Run E2E tests
          command: npm run test:e2e
      - store_artifacts:
          path: playwright-report
          destination: e2e-results

  # Security scanning
  security-scan:
    executor: node-executor
    steps:
      - checkout
      - attach_workspace:
          at: .
      - run:
          name: Run npm audit
          command: npm audit --audit-level=moderate
      - run:
          name: Run Snyk scan
          command: npx snyk test --severity-threshold=high

  # Build Docker image
  build-docker:
    executor: docker/docker
    steps:
      - setup_remote_docker:
          docker_layer_caching: true
      - checkout
      - docker/check
      - docker/build:
          image: $DOCKER_LOGIN/$CIRCLE_PROJECT_REPONAME
          tag: $CIRCLE_SHA1,latest
      - docker/push:
          image: $DOCKER_LOGIN/$CIRCLE_PROJECT_REPONAME
          tag: $CIRCLE_SHA1,latest

  # Deploy to staging
  deploy-staging:
    executor: aws-ecs/default
    steps:
      - aws-ecs/update-service:
          cluster: staging-cluster
          service-name: app-service
          family: app-task
          container-image-name-updates: container=app,tag=$CIRCLE_SHA1
          verify-revision-is-deployed: true
      - run:
          name: Run smoke tests
          command: |
            sleep 30
            curl -f https://staging.example.com/health || exit 1

  # Deploy to production
  deploy-production:
    executor: aws-ecs/default
    steps:
      - aws-ecs/update-service:
          cluster: prod-cluster
          service-name: app-service
          family: app-task
          container-image-name-updates: container=app,tag=$CIRCLE_SHA1
          verify-revision-is-deployed: true
      - run:
          name: Health check
          command: |
            for i in {1..5}; do
              if curl -f https://example.com/health; then
                echo "Health check passed"
                exit 0
              fi
              echo "Attempt $i failed, retrying..."
              sleep 10
            done
            exit 1

workflows:
  version: 2
  build-test-deploy:
    jobs:
      # Build and test in parallel
      - build-and-lint
      - test-unit:
          requires:
            - build-and-lint
      - test-integration:
          requires:
            - build-and-lint
      - test-e2e:
          requires:
            - build-and-lint
          filters:
            branches:
              only:
                - main
                - develop

      # Security scan
      - security-scan:
          requires:
            - test-unit
            - test-integration

      # Build Docker image
      - build-docker:
          requires:
            - security-scan
          filters:
            branches:
              only:
                - main
                - develop

      # Deploy to staging
      - deploy-staging:
          requires:
            - build-docker
          filters:
            branches:
              only: main

      # Deploy to production (manual approval)
      - hold-for-approval:
          type: approval
          requires:
            - deploy-staging
          filters:
            branches:
              only: main

      - deploy-production:
          requires:
            - hold-for-approval
          filters:
            branches:
              only: main
```

## Environment-Specific Deployments

### Development Environment
```yaml
environment:
  name: development
  url: https://dev.example.com
variables:
  DEPLOY_ENV: development
  AUTO_DEPLOY: true
  RUN_MIGRATIONS: true
  ENABLE_DEBUG: true
```

### Staging Environment
```yaml
environment:
  name: staging
  url: https://staging.example.com
variables:
  DEPLOY_ENV: staging
  AUTO_DEPLOY: true
  RUN_MIGRATIONS: true
  ENABLE_DEBUG: false
  REQUIRE_APPROVAL: false
```

### Production Environment
```yaml
environment:
  name: production
  url: https://example.com
variables:
  DEPLOY_ENV: production
  AUTO_DEPLOY: false
  RUN_MIGRATIONS: false
  ENABLE_DEBUG: false
  REQUIRE_APPROVAL: true
  ROLLBACK_ON_FAILURE: true
```

## Secrets Management

### GitHub Actions Secrets
```yaml
# Access secrets in workflows
steps:
  - name: Deploy
    env:
      API_KEY: ${{ secrets.API_KEY }}
      DATABASE_URL: ${{ secrets.DATABASE_URL }}
      AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
      AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    run: ./deploy.sh
```

### Environment-Specific Secrets
```yaml
# Use different secrets per environment
deploy-dev:
  environment: development
  env:
    API_KEY: ${{ secrets.DEV_API_KEY }}
    DATABASE_URL: ${{ secrets.DEV_DATABASE_URL }}

deploy-prod:
  environment: production
  env:
    API_KEY: ${{ secrets.PROD_API_KEY }}
    DATABASE_URL: ${{ secrets.PROD_DATABASE_URL }}
```

### Secret Rotation Strategy
```yaml
# Automatic secret rotation
rotate-secrets:
  schedule:
    - cron: '0 0 1 * *'  # Monthly
  steps:
    - name: Rotate API keys
      run: |
        # Generate new key
        NEW_KEY=$(./generate-key.sh)

        # Update in secrets manager
        aws secretsmanager update-secret \
          --secret-id api-key \
          --secret-string "$NEW_KEY"

        # Update application
        kubectl set env deployment/app API_KEY="$NEW_KEY"
```

### Using External Secrets Managers

#### AWS Secrets Manager
```yaml
steps:
  - name: Configure AWS credentials
    uses: aws-actions/configure-aws-credentials@v4
    with:
      aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
      aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
      aws-region: us-east-1

  - name: Retrieve secrets
    run: |
      SECRET_VALUE=$(aws secretsmanager get-secret-value \
        --secret-id my-app-secrets \
        --query SecretString \
        --output text)
      echo "::add-mask::$SECRET_VALUE"
      echo "SECRET=$SECRET_VALUE" >> $GITHUB_ENV
```

#### HashiCorp Vault
```yaml
steps:
  - name: Import Secrets from Vault
    uses: hashicorp/vault-action@v2
    with:
      url: https://vault.example.com
      token: ${{ secrets.VAULT_TOKEN }}
      secrets: |
        secret/data/app database_url | DATABASE_URL ;
        secret/data/app api_key | API_KEY
```

## Docker Integration

### Multi-Stage Dockerfile
```dockerfile
# Build stage
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

COPY . .
RUN npm run build

# Production stage
FROM node:20-alpine

WORKDIR /app

# Install security updates
RUN apk update && apk upgrade && apk add --no-cache dumb-init

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

# Copy built assets from builder
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --from=builder --chown=nodejs:nodejs /app/package*.json ./

USER nodejs

EXPOSE 3000

# Use dumb-init to handle signals properly
ENTRYPOINT ["dumb-init", "--"]
CMD ["node", "dist/server.js"]

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3000/health', (r) => {process.exit(r.statusCode === 200 ? 0 : 1)})"
```

### Docker Compose for Local CI Testing
```yaml
# docker-compose.ci.yml
version: '3.9'

services:
  app:
    build:
      context: .
      target: builder
    environment:
      NODE_ENV: test
      DATABASE_URL: postgresql://testuser:testpass@postgres:5432/testdb
      REDIS_URL: redis://redis:6379/0
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    command: npm run test

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: testuser
      POSTGRES_PASSWORD: testpass
      POSTGRES_DB: testdb
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U testuser"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
```

## Deployment Strategies

### 1. Blue-Green Deployment
```yaml
# GitHub Actions example
blue-green-deploy:
  steps:
    - name: Deploy to Green environment
      run: |
        # Deploy new version to green
        kubectl apply -f k8s/deployment-green.yml
        kubectl wait --for=condition=available --timeout=300s deployment/app-green

    - name: Run smoke tests on Green
      run: |
        curl -f http://green.example.com/health || exit 1
        ./run-smoke-tests.sh http://green.example.com

    - name: Switch traffic to Green
      run: |
        # Update service to point to green
        kubectl patch service app-service -p '{"spec":{"selector":{"version":"green"}}}'

    - name: Monitor for 5 minutes
      run: |
        sleep 300
        # Check error rates
        ERROR_RATE=$(./check-errors.sh)
        if [ $ERROR_RATE -gt 1 ]; then
          echo "High error rate detected, rolling back"
          exit 1
        fi

    - name: Decommission Blue on success
      if: success()
      run: kubectl delete deployment app-blue

    - name: Rollback to Blue on failure
      if: failure()
      run: |
        kubectl patch service app-service -p '{"spec":{"selector":{"version":"blue"}}}'
        kubectl delete deployment app-green
```

### 2. Canary Deployment
```yaml
# Canary with gradual traffic shift
canary-deploy:
  steps:
    - name: Deploy Canary (10% traffic)
      run: |
        kubectl apply -f k8s/deployment-canary.yml
        kubectl patch service app-service --type=json -p='[
          {"op": "add", "path": "/spec/selector/track", "value": "canary"}
        ]'
        # Configure ingress for 10% traffic to canary
        kubectl apply -f k8s/ingress-canary-10.yml

    - name: Monitor Canary for 15 minutes
      run: |
        sleep 900
        ./check-metrics.sh canary

    - name: Increase to 25% traffic
      run: |
        kubectl apply -f k8s/ingress-canary-25.yml
        sleep 900
        ./check-metrics.sh canary

    - name: Increase to 50% traffic
      run: |
        kubectl apply -f k8s/ingress-canary-50.yml
        sleep 900
        ./check-metrics.sh canary

    - name: Promote Canary to Stable
      if: success()
      run: |
        kubectl apply -f k8s/ingress-canary-100.yml
        kubectl label deployment app-canary track=stable
        kubectl delete deployment app-stable

    - name: Rollback Canary
      if: failure()
      run: |
        kubectl delete deployment app-canary
        kubectl apply -f k8s/ingress-stable-100.yml
```

### 3. Rolling Deployment
```yaml
# Kubernetes rolling update
rolling-deploy:
  steps:
    - name: Update deployment with rolling strategy
      run: |
        kubectl set image deployment/app \
          app=$IMAGE_TAG \
          --record

    - name: Monitor rollout
      run: |
        kubectl rollout status deployment/app --timeout=10m

    - name: Verify deployment
      run: |
        kubectl get pods -l app=myapp
        curl -f https://example.com/health

    - name: Rollback if needed
      if: failure()
      run: kubectl rollout undo deployment/app
```

## Common CI/CD Patterns

### 1. Monorepo Pipeline with Path Filtering
```yaml
name: Monorepo CI/CD

on:
  push:
    branches: [main]

jobs:
  changes:
    runs-on: ubuntu-latest
    outputs:
      frontend: ${{ steps.filter.outputs.frontend }}
      backend: ${{ steps.filter.outputs.backend }}
      shared: ${{ steps.filter.outputs.shared }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v2
        id: filter
        with:
          filters: |
            frontend:
              - 'apps/frontend/**'
              - 'packages/shared/**'
            backend:
              - 'apps/backend/**'
              - 'packages/shared/**'
            shared:
              - 'packages/shared/**'

  build-frontend:
    needs: changes
    if: needs.changes.outputs.frontend == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run build --workspace=apps/frontend

  build-backend:
    needs: changes
    if: needs.changes.outputs.backend == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run build --workspace=apps/backend
```

### 2. Matrix Testing Across Versions
```yaml
test-matrix:
  strategy:
    matrix:
      os: [ubuntu-latest, windows-latest, macos-latest]
      node: [18, 20, 21]
      include:
        - os: ubuntu-latest
          node: 20
          coverage: true
      exclude:
        - os: macos-latest
          node: 18
  runs-on: ${{ matrix.os }}
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: ${{ matrix.node }}
    - run: npm ci
    - run: npm test
    - if: matrix.coverage
      run: npm run coverage
```

### 3. Conditional Deployments
```yaml
deploy:
  if: |
    github.event_name == 'push' &&
    github.ref == 'refs/heads/main' &&
    !contains(github.event.head_commit.message, '[skip ci]')
  steps:
    - name: Deploy
      run: ./deploy.sh
```

### 4. Scheduled Pipeline for Maintenance
```yaml
name: Nightly Maintenance

on:
  schedule:
    - cron: '0 2 * * *'  # 2 AM UTC daily
  workflow_dispatch:  # Manual trigger

jobs:
  update-dependencies:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Update dependencies
        run: |
          npm update
          npm audit fix

      - name: Create PR if changes
        uses: peter-evans/create-pull-request@v5
        with:
          commit-message: 'chore: update dependencies'
          title: 'Automated Dependency Updates'
          body: 'Automated dependency updates from nightly job'
          branch: automated-updates
```

### 5. Parallel Job Execution
```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - run: npm run lint

  test-unit:
    runs-on: ubuntu-latest
    steps:
      - run: npm run test:unit

  test-integration:
    runs-on: ubuntu-latest
    steps:
      - run: npm run test:integration

  # This runs only after all parallel jobs complete
  deploy:
    needs: [lint, test-unit, test-integration]
    runs-on: ubuntu-latest
    steps:
      - run: ./deploy.sh
```

### 6. Reusable Workflows
```yaml
# .github/workflows/reusable-deploy.yml
name: Reusable Deploy

on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      image-tag:
        required: true
        type: string
    secrets:
      deployment-token:
        required: true

jobs:
  deploy:
    environment: ${{ inputs.environment }}
    runs-on: ubuntu-latest
    steps:
      - name: Deploy
        run: |
          ./deploy.sh ${{ inputs.environment }} ${{ inputs.image-tag }}
        env:
          TOKEN: ${{ secrets.deployment-token }}

# .github/workflows/main.yml
name: Main Pipeline

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: docker build -t myapp:${{ github.sha }} .

  deploy-staging:
    needs: build
    uses: ./.github/workflows/reusable-deploy.yml
    with:
      environment: staging
      image-tag: ${{ github.sha }}
    secrets:
      deployment-token: ${{ secrets.STAGING_TOKEN }}
```

## Security Best Practices

### 1. Principle of Least Privilege
```yaml
# Use minimal permissions
permissions:
  contents: read
  packages: write
  security-events: write
  pull-requests: write
```

### 2. Secret Scanning
```yaml
secret-scan:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
      with:
        fetch-depth: 0  # Full history for better detection

    - name: Run Gitleaks
      uses: gitleaks/gitleaks-action@v2
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

    - name: Run TruffleHog
      uses: trufflesecurity/trufflehog@main
      with:
        path: ./
        base: main
        head: HEAD
```

### 3. Supply Chain Security
```yaml
supply-chain-security:
  steps:
    - name: Generate SBOM
      uses: anchore/sbom-action@v0
      with:
        format: spdx-json
        output-file: sbom.spdx.json

    - name: Scan SBOM
      uses: anchore/scan-action@v3
      with:
        sbom: sbom.spdx.json
        fail-build: true
        severity-cutoff: high

    - name: Sign artifacts with Cosign
      run: |
        cosign sign --key cosign.key ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
```

### 4. Dependency Pinning
```yaml
# Pin actions to commit SHA
steps:
  - uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11  # v4.1.1
  - uses: actions/setup-node@60edb5dd545a775178f52524783378180af0d1f8  # v4.0.2
```

### 5. Audit Logging
```yaml
audit-log:
  steps:
    - name: Log deployment
      run: |
        curl -X POST ${{ secrets.AUDIT_WEBHOOK }} \
          -H "Content-Type: application/json" \
          -d '{
            "event": "deployment",
            "environment": "${{ env.ENVIRONMENT }}",
            "version": "${{ github.sha }}",
            "actor": "${{ github.actor }}",
            "timestamp": "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'"
          }'
```

### 6. Network Security
```yaml
# Restrict network access
deploy:
  runs-on: ubuntu-latest
  steps:
    - name: Deploy through bastion
      run: |
        ssh -o StrictHostKeyChecking=yes \
            -i ~/.ssh/deploy_key \
            deploy@bastion.example.com \
            "kubectl apply -f deployment.yml"
```

## Troubleshooting

### Common Issues Checklist

#### Pipeline Fails
- [ ] Check workflow syntax with `act` or GitHub Actions validator
- [ ] Verify all required secrets are set
- [ ] Check permissions are sufficient
- [ ] Review job dependencies and ordering
- [ ] Verify runner has enough resources

#### Tests Fail in CI but Pass Locally
- [ ] Check for timezone differences
- [ ] Verify environment variables are set correctly
- [ ] Check for race conditions in parallel tests
- [ ] Ensure database is properly seeded
- [ ] Check for file path differences (case sensitivity)

#### Deployment Fails
- [ ] Verify credentials and permissions
- [ ] Check target environment is accessible
- [ ] Review deployment logs
- [ ] Verify image exists in registry
- [ ] Check resource quotas and limits

#### Slow Pipeline
- [ ] Enable caching for dependencies
- [ ] Run jobs in parallel where possible
- [ ] Use matrix builds efficiently
- [ ] Optimize Docker build layers
- [ ] Use self-hosted runners for better performance

### Debug Mode
```yaml
# Enable debug logging
jobs:
  debug:
    runs-on: ubuntu-latest
    steps:
      - name: Enable debug mode
        run: echo "ACTIONS_STEP_DEBUG=true" >> $GITHUB_ENV

      - name: Debug information
        run: |
          echo "Runner OS: $RUNNER_OS"
          echo "Runner Arch: $RUNNER_ARCH"
          echo "Node version: $(node --version)"
          echo "NPM version: $(npm --version)"
          env | sort
```

### Testing Workflows Locally
```bash
# Install act
brew install act  # macOS
# or
curl https://raw.githubusercontent.com/nektos/act/master/install.sh | sudo bash

# Run workflow locally
act -j build

# Run with secrets
act -j deploy --secret-file .secrets

# List available jobs
act -l
```

### Rollback Strategies
```yaml
rollback:
  if: failure()
  steps:
    - name: Identify last successful deployment
      run: |
        LAST_GOOD=$(git log --grep="Deploy successful" -1 --format=%H)
        echo "ROLLBACK_SHA=$LAST_GOOD" >> $GITHUB_ENV

    - name: Rollback deployment
      run: |
        kubectl rollout undo deployment/app
        # or
        kubectl set image deployment/app app=$REGISTRY/app:$ROLLBACK_SHA

    - name: Verify rollback
      run: |
        kubectl rollout status deployment/app
        curl -f https://example.com/health
```

## CI/CD Setup Checklist

### Initial Setup
- [ ] Choose CI/CD platform (GitHub Actions, GitLab CI, CircleCI, etc.)
- [ ] Set up repository integration
- [ ] Configure branch protection rules
- [ ] Define environment strategy (dev, staging, prod)
- [ ] Set up secrets and credentials
- [ ] Configure notifications (Slack, email, etc.)

### Pipeline Configuration
- [ ] Create workflow/pipeline file
- [ ] Define triggers (push, PR, schedule, manual)
- [ ] Configure build stage
- [ ] Set up test stage with proper test databases
- [ ] Add security scanning
- [ ] Configure artifact storage
- [ ] Set up deployment stages

### Testing
- [ ] Unit tests run automatically
- [ ] Integration tests with proper fixtures
- [ ] E2E tests on staging
- [ ] Test coverage reporting
- [ ] Performance testing (if applicable)

### Security
- [ ] Secret scanning enabled
- [ ] Dependency vulnerability scanning
- [ ] Container image scanning
- [ ] SAST/DAST configured
- [ ] Audit logging enabled
- [ ] Least privilege permissions

### Deployment
- [ ] Automated deployment to dev
- [ ] Manual approval for staging
- [ ] Manual approval for production
- [ ] Health checks after deployment
- [ ] Rollback strategy defined
- [ ] Deployment notifications

### Monitoring
- [ ] Pipeline success/failure notifications
- [ ] Deployment tracking
- [ ] Performance metrics
- [ ] Error tracking
- [ ] Log aggregation

## Integration with Other Skills

### Works Well With:
- **security-scanner** - Integrate security checks into pipelines
- **test-generator** - Generate tests before CI runs
- **env-validator** - Validate environment configs per stage
- **git-workflow-helper** - Proper commits trigger proper pipelines
- **documentation-generator** - Auto-generate docs on deployment

### Example Integration:
```yaml
jobs:
  comprehensive-checks:
    steps:
      # Security scan
      - name: Run security scanner
        run: claude-skill security-scanner --path ./src

      # Generate missing tests
      - name: Generate tests
        run: claude-skill test-generator --coverage-threshold 80

      # Validate environment
      - name: Validate environment
        run: claude-skill env-validator --env production

      # Update documentation
      - name: Generate documentation
        run: claude-skill documentation-generator --format markdown
```

## Resources

### Documentation
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitLab CI/CD Documentation](https://docs.gitlab.com/ee/ci/)
- [CircleCI Documentation](https://circleci.com/docs/)
- [Jenkins Documentation](https://www.jenkins.io/doc/)
- [Azure DevOps Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/)

### Best Practices
- [GitHub Actions Best Practices](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
- [The Twelve-Factor App](https://12factor.net/)
- [GitLab CI/CD Best Practices](https://docs.gitlab.com/ee/ci/pipelines/pipeline_efficiency.html)
- [CircleCI Best Practices](https://circleci.com/blog/config-best-practices-dependency-caching/)

### Security
- [OWASP CI/CD Security](https://owasp.org/www-project-devsecops-guideline/)
- [GitHub Security Best Practices](https://docs.github.com/en/code-security)
- [Supply Chain Security](https://slsa.dev/)
- [Sigstore for Artifact Signing](https://www.sigstore.dev/)

### Tools
- [act - Run GitHub Actions locally](https://github.com/nektos/act)
- [GitLab Runner](https://docs.gitlab.com/runner/)
- [Snyk - Security scanning](https://snyk.io/)
- [Trivy - Container scanning](https://github.com/aquasecurity/trivy)
- [Renovate - Dependency updates](https://github.com/renovatebot/renovate)

### Learning
- [CI/CD with GitHub Actions Course](https://lab.github.com/githubtraining/github-actions:-continuous-integration)
- [GitLab CI/CD Tutorial](https://docs.gitlab.com/ee/ci/quick_start/)
- [CircleCI Academy](https://academy.circleci.com/)
- [Continuous Delivery Book](https://continuousdelivery.com/)

## Example Usage

```
User: "Set up CI/CD for my Node.js application with GitHub Actions"