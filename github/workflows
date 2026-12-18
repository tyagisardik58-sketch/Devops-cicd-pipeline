name: AWS CI/CD Deployment Pipeline

on:
  push:
    branches: [ "main" ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Source Code
        uses: actions/checkout@v4

      - name: Validate HTML File
        run: |
          test -f index.html
          echo "Build verification passed!"

      - name: Package Deployment Artifact
        run: |
          mkdir -p dist
          cp index.html dist/
          echo "Artifact packaged and ready for AWS S3/EC2 deployment."
