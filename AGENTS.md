# Stella's Dubbing Player - Agent Instructions

## 1. Project identity

- Project: Stella's Dubbing Player
- Package: com.example.stellasdubbingplayer
- Platform: Android
- Application language: Kotlin
- Native components: C++ through Android NDK
- Playback engine: AndroidX Media3 / ExoPlayer
- TTS engines:
  - Kokoro-82M INT8: quality-oriented option
  - Piper VITS Medium: efficiency-oriented option
- Primary GPU target: ARM Mali GPUs, including Mali-G610.

## 2. ABSOLUTE BUILD RULE

NEVER compile, assemble, package, or build the Android application locally.

Do not run:
- ./gradlew assembleDebug
- ./gradlew assembleRelease
- ./gradlew build
- ./gradlew bundleDebug
- ./gradlew bundleRelease
- Local APK/AAB build commands
- Local Android emulator builds
- Android Studio build operations

Do not install Android Studio, an Android SDK, an NDK, an emulator,
or large build dependencies just to perform local builds.

Android compilation and build validation MUST happen through
the repository's GitHub Actions CI/CD workflows.

This rule applies to both Kotlin and native C++ Android components.

## 3. Local validation

Local work is limited to lightweight, non-build checks.

Allowed examples:
- git status
- git diff
- git diff --check
- git log
- Static source inspection
- Reviewing Kotlin, C++, Gradle, XML, and manifest files
- Formatting and syntax checks that do not compile or link the Android app
- Existing lightweight linters, only when they do not trigger Android builds

Do not download large toolchains or dependencies to work around a
failed local check.

If a check requires Android compilation, move it to GitHub Actions.

Never report a successful build based only on source inspection.

## 4. GitHub is the build source of truth

Use the integrated GitHub repository and GitHub Actions for:
- Kotlin compilation
- C++/NDK compilation
- Android packaging
- Unit and instrumentation tests
- Static analysis configured in CI
- APK/AAB generation
- Build failure diagnosis

Before changing CI configuration:
1. Inspect existing workflows in .github/workflows/.
2. Understand their triggers, jobs, dependencies, and artifacts.
3. Reuse existing workflows where possible.
4. Avoid creating duplicate workflows without a clear reason.

Never weaken CI checks merely to obtain a green result.

## 5. Git and SSH

Inspect the repository before making changes:

    git status --short --branch
    git remote -v
    git log -5 --oneline

Check GitHub CLI authentication:

    gh auth status

Check SSH authentication:

    ssh -T git@github.com

GitHub may return exit code 1 even when SSH authentication succeeds.
Read the response message rather than treating that exit code alone
as proof of failure.

Use the existing SSH remote when pushing.

Do not expose, print, commit, or request private SSH keys or tokens.

Do not overwrite remote history or force-push unless explicitly
authorized.

Only push commits when the user's task or explicit authorization
permits it.

## 6. GitHub Actions monitoring commands

Run these from the repository root.

List workflows:

    gh workflow list

List the latest CI/CD runs:

    gh run list --limit 10

List runs for the current branch:

    gh run list --branch "$(git branch --show-current)" --limit 10

List currently running workflows:

    gh run list --status in_progress --limit 10

Inspect a particular run:

    gh run view RUN_ID

Watch a run until it finishes:

    gh run watch RUN_ID --exit-status

Read failed job logs:

    gh run view RUN_ID --log-failed

Read complete logs:

    gh run view RUN_ID --log

Open a run in the browser:

    gh run view RUN_ID --web

Replace RUN_ID with the actual numeric workflow run ID.

After pushing an authorized change:
1. Find the run associated with the pushed commit.
2. Confirm that it is testing the latest commit SHA.
3. Watch the run until completion.
4. Inspect failed job logs if unsuccessful.
5. Fix the underlying issue.
6. Push the correction only when authorized.
7. Verify the new CI run.

Never assume that an older successful run validates newer changes.

Do not automatically rerun, cancel, disable, or modify workflows
unless the task requires it or the user authorizes it.

## 7. Context recovery

If conversation context is missing, reset, or becomes unreliable:

1. Read this AGENTS.md file again.
2. Read README.md and relevant project documentation.
3. Inspect git status and recent commits.
4. Inspect the current branch and remote.
5. Inspect the relevant source files before editing.
6. Inspect existing GitHub Actions workflows.
7. Check the latest CI/CD run and its commit SHA.
8. Continue from the actual repository state.

Never invent previous decisions, completed work, test results,
or CI status.

The Git repository is the source of truth for project state.

## 8. Architecture rules

- Keep the playback engine based on Media3 / ExoPlayer.
- Do not introduce VLC as a second playback engine.
- Keep subtitle extraction and TTS independent of the UI.
- Synchronize generated speech against the Media3 playback clock.
- Support pause, resume, seeking, and playback-speed changes.
- Keep Kokoro and Piper behind a common replaceable TTS interface.
- Keep generated audio in a bounded cache.
- Avoid unnecessarily decoding or transcoding the video.
- Preserve hardware-accelerated video playback.
- Design for Mali GPU compatibility, but verify actual Vulkan or
  GPU delegate support instead of assuming it.
- Provide CPU fallback where practical.
- Keep Kotlin/JNI boundaries clear and minimize unnecessary JNI calls.

## 9. Engineering standards

- Inspect existing code before modifying it.
- Prefer small, reviewable changes.
- Avoid unnecessary dependencies.
- Preserve licenses and attribution for third-party models and libraries.
- Do not invent APIs or claim unsupported hardware acceleration.
- Handle errors explicitly.
- Add tests for new behavior where practical.
- Do not hide failures or silently remove functionality.
- Review the final diff before reporting completion.

## 10. Final report

At the end of each task, report:

1. What changed.
2. Files modified.
3. Checks performed locally.
4. Git commit and push status.
5. GitHub Actions run ID and commit SHA, if available.
6. CI/CD result: success, failure, pending, or not triggered.
7. Remaining issues.

Clearly distinguish local static checks from successful GitHub
Actions builds.

A task is not considered CI-verified until the corresponding
GitHub Actions run has completed successfully.
