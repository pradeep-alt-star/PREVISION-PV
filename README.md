
name: Build Prevision Android APK

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build-apk:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          ref: main
          fetch-depth: 1

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Install dependencies
        run: npm install

      - name: Add and sync Android platform
        run: |
          if [ ! -d "android" ]; then
            npx cap add android
          fi
          npx cap sync android

      - name: Build Debug APK
        working-directory: android
        run: |
          chmod +x gradlew
          ./gradlew assembleDebug

      - name: Upload Prevision APK
        uses: actions/upload-artifact@v4
        with:
          name: Prevision-APK
          path: android/app/build/outputs/apk/debug/app-debug.apk
          fatal: couldn't find remote ref 65e6ad79c7fd99e64f641ecfa02bf00ab8b80c86d28eb4200a77a0254acf73bfThe process '/usr/bin/git' failed with exit code 1282026-12-22T07:05:59.8035763Z Current runner version: '2.338.2'
2026-12-22T07:05:59.8061893Z ##[group]Runner Image Provisioner
2026-12-22T07:05:59.8062778Z Hosted Compute Agent
2026-12-22T07:05:59.8063493Z Version: 20261207.648
2026-12-22T07:05:59.8064163Z Commit: 28fb6ac5947595b6550f32bd231881ac121b6eb5
2026-12-22T07:05:59.8064940Z Build Date: 2026-12-07T12:11:09Z
2026-12-22T07:05:59.8065726Z Worker ID: {0fad8fe4-524f-4950-9d0a-9159d1d56bb1}
2026-12-22T07:05:59.8066860Z Region: westcentralus
2026-12-22T07:05:59.8067568Z Cloud: Azure
2026-12-22T07:05:59.8068139Z ##[endgroup]
2026-12-22T07:05:59.8069666Z ##[group]Operating System
2026-12-22T07:05:59.8070383Z Ubuntu
2026-12-22T07:05:59.8070944Z 26.04.1
2026-12-22T07:05:59.8071555Z LTS
2026-12-22T07:05:59.8072111Z ##[endgroup]
2026-12-22T07:05:59.8072680Z ##[group]Runner Image
2026-12-22T07:05:59.8073422Z Image: ubuntu-26.04
2026-12-22T07:05:59.8074032Z Version: 20261214.36.1
2026-12-22T07:05:59.8075362Z Included Software: https://github.com/actions/runner-images/blob/ubuntu26/20261214.36/images/ubuntu/Ubuntu2604-Readme.md
2026-12-22T07:05:59.8077221Z Image Release: https://github.com/actions/runner-images/releases/tag/ubuntu26%2F20261214.36
2026-12-22T07:05:59.8078364Z ##[endgroup]
2026-12-22T07:05:59.8079967Z ##[group]GITHUB_TOKEN Permissions
2026-12-22T07:05:59.8082323Z Contents: read
2026-12-22T07:05:59.8082992Z Metadata: read
2026-12-22T07:05:59.8083667Z Packages: read
2026-12-22T07:05:59.8084263Z ##[endgroup]
2026-12-22T07:05:59.8086729Z Secret source: Actions
2026-12-22T07:05:59.8087852Z Cache mode: write
2026-12-22T07:05:59.8088605Z Prepare workflow directory
2026-12-22T07:05:59.8467727Z Prepare all required actions
2026-12-22T07:05:59.8536156Z Getting action download info
2026-12-22T07:06:00.2541320Z Download action repository 'actions/checkout@v4' (SHA:11d5960a326750d5838078e36cf38b85af677262)
2026-12-22T07:06:00.3770176Z Download action repository 'actions/setup-node@v4' (SHA:49933ea5288caeca8642d1e84afbd3f7d6820020)
2026-12-22T07:06:00.4873865Z Download action repository 'actions/setup-java@v4' (SHA:cf277c60eb25467037889841efdb72551f06f6c3)
2026-12-22T07:06:01.1075244Z Download action repository 'actions/upload-artifact@v4' (SHA:ea165f8d65b6e75b540449e92b4886f43607fa02)
2026-12-22T07:06:01.3969985Z Complete job name: build-apk
2026-12-22T07:06:01.5964286Z ##[group]Run actions/checkout@v4
2026-12-22T07:06:01.5965780Z with:
2026-12-22T07:06:01.5966961Z   repository: pradeep-alt-star/PREVISION-PV
2026-12-22T07:06:01.5976502Z   token: ***
2026-12-22T07:06:01.5977425Z   ssh-strict: true
2026-12-22T07:06:01.5978369Z   ssh-user: git
2026-12-22T07:06:01.5979339Z   persist-credentials: true
2026-12-22T07:06:01.5980389Z   clean: true
2026-12-22T07:06:01.5981355Z   sparse-checkout-cone-mode: true
2026-12-22T07:06:01.5982490Z   fetch-depth: 1
2026-12-22T07:06:01.5983430Z   fetch-tags: false
2026-12-22T07:06:01.5984405Z   show-progress: true
2026-12-22T07:06:01.5985375Z   lfs: false
2026-12-22T07:06:01.5986373Z   submodules: false
2026-12-22T07:06:01.5987355Z   set-safe-directory: true
2026-12-22T07:06:01.5988483Z   allow-unsafe-pr-checkout: false
2026-12-22T07:06:01.5989911Z ##[endgroup]
2026-12-22T07:06:01.7056753Z Syncing repository: pradeep-alt-star/PREVISION-PV
2026-12-22T07:06:01.7061235Z ##[group]Getting Git version info
2026-12-22T07:06:01.7063743Z Working directory is '/home/runner/work/PREVISION-PV/PREVISION-PV'
2026-12-22T07:06:01.7067479Z [command]/usr/bin/git version
2026-12-22T07:06:01.7069117Z git version 2.56.1
2026-12-22T07:06:01.7080437Z ##[endgroup]
2026-12-22T07:06:01.7089392Z Temporarily overriding HOME='/home/runner/work/_temp/d027e0c1-3fe7-42c3-bf38-e9a2fe4fbcaa' before making global git config changes
2026-12-22T07:06:01.7093708Z Adding repository directory to the temporary git global config as a safe directory
2026-12-22T07:06:01.7097700Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/PREVISION-PV/PREVISION-PV
2026-12-22T07:06:01.7155538Z Deleting the contents of '/home/runner/work/PREVISION-PV/PREVISION-PV'
2026-12-22T07:06:01.7159123Z ##[group]Initializing the repository
2026-12-22T07:06:01.7162684Z [command]/usr/bin/git init /home/runner/work/PREVISION-PV/PREVISION-PV
2026-12-22T07:06:01.7246570Z hint: Using 'master' as the name for the initial branch. This default branch name
2026-12-22T07:06:01.7249199Z hint: will change to "main" in Git 3.0. To configure the initial branch name
2026-12-22T07:06:01.7268393Z hint: to use in all of your new repositories, which will suppress this warning,
2026-12-22T07:06:01.7271177Z hint: call:
2026-12-22T07:06:01.7272940Z hint:
2026-12-22T07:06:01.7274389Z hint: 	git config --global init.defaultBranch <name>
2026-12-22T07:06:01.7276353Z hint:
2026-12-22T07:06:01.7277941Z hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
2026-12-22T07:06:01.7280374Z hint: 'development'. The just-created branch can be renamed via this command:
2026-12-22T07:06:01.7283024Z hint:
2026-12-22T07:06:01.7284328Z hint: 	git branch -m <name>
2026-12-22T07:06:01.7285723Z hint:
2026-12-22T07:06:01.7287661Z hint: Disable this message with "git config set advice.defaultBranchName false"
2026-12-22T07:06:01.7290307Z Initialized empty Git repository in /home/runner/work/PREVISION-PV/PREVISION-PV/.git/
2026-12-22T07:06:01.7294529Z [command]/usr/bin/git remote add origin https://github.com/pradeep-alt-star/PREVISION-PV
2026-12-22T07:06:01.7319801Z ##[endgroup]
2026-12-22T07:06:01.7322229Z ##[group]Disabling automatic garbage collection
2026-12-22T07:06:01.7324712Z [command]/usr/bin/git config --local gc.auto 0
2026-12-22T07:06:01.7365455Z ##[endgroup]
2026-12-22T07:06:01.7368081Z ##[group]Setting up auth
2026-12-22T07:06:01.7372076Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-22T07:06:01.7423753Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-22T07:06:01.7868597Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-22T07:06:01.7916005Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-22T07:06:01.8225283Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-22T07:06:01.8263084Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-22T07:06:01.8567184Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2026-12-22T07:06:01.8618250Z ##[endgroup]
2026-12-22T07:06:01.8619827Z ##[group]Fetching the repository
2026-12-22T07:06:01.8632671Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +1db08bb5f885fba8a940050df3faf35ca9bfea69ab60920d876240e408031f0a:refs/remotes/origin/main
2026-12-22T07:06:02.1616344Z ##[error]fatal: couldn't find remote ref 1db08bb5f885fba8a940050df3faf35ca9bfea69ab60920d876240e408031f0a
2026-12-22T07:06:02.1633677Z The process '/usr/bin/git' failed with exit code 128
2026-12-22T07:06:02.1635256Z Waiting 11 seconds before trying again
2026-12-22T07:06:13.1658718Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +1db08bb5f885fba8a940050df3faf35ca9bfea69ab60920d876240e408031f0a:refs/remotes/origin/main
2026-12-22T07:06:13.4537962Z ##[error]fatal: couldn't find remote ref 1db08bb5f885fba8a940050df3faf35ca9bfea69ab60920d876240e408031f0a
2026-12-22T07:06:13.4571807Z The process '/usr/bin/git' failed with exit code 128
2026-12-22T07:06:13.4572629Z Waiting 12 seconds before trying again
2026-12-22T07:06:25.4596858Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +1db08bb5f885fba8a940050df3faf35ca9bfea69ab60920d876240e408031f0a:refs/remotes/origin/main
2026-12-22T07:06:25.6908472Z ##[error]fatal: couldn't find remote ref 1db08bb5f885fba8a940050df3faf35ca9bfea69ab60920d876240e408031f0a
2026-12-22T07:06:25.6980125Z ##[error]The process '/usr/bin/git' failed with exit code 128
2026-12-22T07:06:25.7267366Z Post job cleanup.
2026-12-22T07:06:25.8136753Z [command]/usr/bin/git version
2026-12-22T07:06:25.8182304Z git version 2.56.1
2026-12-22T07:06:25.8219829Z Temporarily overriding HOME='/home/runner/work/_temp/4462a098-5958-4778-a237-f63b32bd1d42' before making global git config changes
2026-12-22T07:06:25.8221192Z Adding repository directory to the temporary git global config as a safe directory
2026-12-22T07:06:25.8225534Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/PREVISION-PV/PREVISION-PV
2026-12-22T07:06:25.8267959Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-22T07:06:25.8308170Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-22T07:06:25.8667707Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-22T07:06:25.8686790Z http.https://github.com/.extraheader
2026-12-22T07:06:25.8689007Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2026-12-22T07:06:25.8724163Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-22T07:06:25.9068619Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-22T07:06:25.9109984Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-22T07:06:25.9578352Z Cleaning up orphan processes
2026-12-22T07:06:25.9972531Z ##[warning]Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
