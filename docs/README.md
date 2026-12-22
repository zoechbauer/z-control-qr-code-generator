# Documentation Overview

This folder contains all documentation, guides, and helper tools for the **z&#8209;control QR Code Generator** app.

## A. Programming

- **[coding-guidelines.md](./coding-guidelines.md)**  
  Clean code principles and best practices for naming, functions, error handling, formatting, and testing.

- **[npm-dependency-workflow.md](./npm-dependency-workflow.md)**  
  Fresh-clone setup, lockfile rules, dependency maintenance, npm audit handling, and commit/release checklists.

- **[standalone-config.md](./standalone-config.md)**  
  Guide to using Angular's standalone components and ApplicationConfig for centralized provider management without NgModules.

- **[checklist-update-objects.md](./checklist-update-objects.md)**  
  Checklist for safely updating nested objects in Angular/TypeScript, including immutability, merging strategies, and unit testing.

- **[Samsung_Galaxy_J5_Android9 folder](./Samsung_Galaxy_J5_Android9)**  
  Screenshots are included here that document the different behavior on older phones with smaller displays.

### Github Copilot

- **[GitHub-Copilot-in-VSCode.md](./GitHub-Copilot-in-VSCode.md)**  
  Practical guidance on using GitHub Copilot in VS Code to improve development speed and productivity.

- **[github-copilot-support.md](./github-copilot-support.md)**  
  Support resources and guidance for troubleshooting GitHub Copilot usage and configuration.

### Unit Testing

Guides for setting up, running, and improving Angular unit tests with Karma and Jasmine, including practical fixes and learning resources.

- **[karma-test-runner-scrolling-fix.md](./unit-tests/karma-test-runner-scrolling-fix.md)**  
  Fixes a Karma runner issue where Jasmine results can be cut off by Ionic global styles. Includes the dedicated `test-runner.scss` override for the test context.

- **[unit-testing-tutorials.md](./unit-tests/unit-testing-tutorials.md)**  
  Curated tutorials and resources for learning Angular unit testing with Karma and Jasmine, from setup basics to best practices.

- **[jasmine-vs-vitest.md](./unit-tests/jasmine-vs-vitest.md)**  
  Compares Jasmine and Vitest for Angular projects, including features, performance, ecosystem, and when to choose each option.

- **[unit-testing-learning-roadmap.md](./unit-tests/unit-testing-learning-roadmap.md)**  
  A structured roadmap for mastering Angular unit testing, with recommended docs, courses, and hands-on practice steps.

- **[unit-testing-quick-reference.md](./unit-tests/unit-testing-quick-reference.md)**  
  A compact command reference for running and troubleshooting Angular unit tests with Karma and Jasmine.

### Capacitor

- **[capacitor-8-upgrade-checklist.md](./capacitor-8-upgrade-checklist.md)**  
  Step-by-step instructions for upgrading from Capacitor 7 to 8, including dependency updates, Gradle configuration, and Kotlin fixes.

- **[ionic-capacitor-splash-screens-guide.md](./ionic-capacitor-splash-screens-guide.md)**  
  This guide explains how to create and implement icons and splash screens for Ionic/Capacitor apps using the official `@capacitor/assets` tool.

### Android

- **[ANDROID_BACKUP_STRATEGY.md](./ANDROID_BACKUP_STRATEGY.md)**  
  Guide to backing up and restoring Android deployment files, with a security checklist for protecting sensitive deployment assets.

- **[clean-android-build-step-by-step.md](./clean-android-build-step-by-step.md)**  
  Summary of Android and Gradle updates for the `z-control QR Code` project, including build and testing process notes.

- **[clean-android-build-step-by-step.md](./clean-android-build-step-by-step.md)**  
  Detailed guide for performing a clean Android build, including cleaning artifacts, syncing assets, and rebuilding in Android Studio.

- **[ANDROID_PLAY_RELEASE_DEBUGGING.md](./ANDROID_PLAY_RELEASE_DEBUGGING.md)**  
  Guide for installing and diagnosing the signed Android release build on physical devices, comparing Play Store installations with local builds using Android Studio or bundletool.

- **[ANDROID_BUILD_UPDATE.md](./ANDROID_BUILD_UPDATE.md)**  
  This document summarizes the Android and Gradle updates made on 24 November 2026 on the `z-control QR Code` project, and is used as an internal reference for the build and testing process.

## B. Installation

- **[mobile-installation-guide.md](./mobile-installation-guide.md)**  
  Instructions for installing the app locally on Android devices, including prerequisites, APK building, and troubleshooting installation problems.

## C. Troubleshooting

- **[mobile-problem-fixed.md](./mobile-problem-fixed.md)**  
  Documents resolved issues, such as the accordion toggle error and Gradle/Kotlin compatibility fixes for stable mobile deployment.

- **[solving-installation-problems-android.md](./solving-installation-problems-android.md)**  
  Troubleshooting guide for the "requestAccordionToggle is not a function" error in production builds, with solutions for build optimization and dependency updates.

- **[fix-invalid-source-release-21-problem.md](./fix-invalid-source-release-21-problem.md)**  

  Solution for the "invalid source release: 21" error during Android builds, with steps to force Java 17 compatibility in Gradle.

- **[clean-android-build-step-by-step.md](./clean-android-build-step-by-step.md)**  
  Detailed guide for performing a clean Android build, including cleaning artifacts, syncing assets, and rebuilding in Android Studio.

- **[ANDROID_PLAY_RELEASE_DEBUGGING.md](./ANDROID_PLAY_RELEASE_DEBUGGING.md)**  
  Guide for installing and diagnosing the signed Android release build on physical devices, comparing Play Store installations with local builds using Android Studio or bundletool.

## D. Google Play Store Publication

- **[Google-Play-Store-Publication-Guide.md](./upload-to-google-playstore/docs/Google-Play-Store-Publication-Guide.md)**  
  Complete step-by-step guide for publishing to Google Play Store, covering 24 steps across 6 phases from app creation through post-launch management. Includes build instructions, testing workflows, submission checklists, and troubleshooting.

  <i>Note: This document contains information from the **z-control Translator app** publication process that is used as a reference for the setup app. The setup app is used for creating new apps that will be deployed on Google Play and will follow a similar publication workflow, but with its own specific details and assets.</i>

- **[Update-Notification-Guide.md](./upload-to-google-playstore/docs/Update-Notification-Guide.md)**  
  Guide to app update notifications covering closed testing and production releases. Explains how to monitor test updates, how users get notified of new versions, automatic vs. manual updates, and optional in-app update strategies.

- **[ionic-capacitor-splash-screens-guide.md](./upload-to-google-playstore/docs/ionic-capacitor-splash-screens-guide.md)**  
  Guide to creating and implementing app icons and splash screens for Android using @capacitor/assets or manual drawable generation. Includes image specifications, tools, and troubleshooting tips.

- **[README of tool-templates folder](./upload-to-google-playstore/tool-templates/README.md)**  
  Reference templates used by the z-control Translator app that can be adapted for new apps. Open [folder](./upload-to-google-playstore/tool-templates)

## E. Upgrade from Angular 18 to Angular 20

- **[upgrade-info.md](./upgrade-ng20/upgrade-info.md)  
  Guide to upgrade to Angular 20.

- src-folder structure of ng 20 app and ng 18 app can be found in [upgrade-ng20 folder](./upgrade-ng20)

## F. Set Up a New Development Notebook

- **[setup-new-dev-notebook.md](./setup-new-notebook/setup-new-dev-notebook.md)**  
  A guide to setting up the essential development tools for running the **z&#8209;control Ionic Setup** app.

---

### How to Use This Folder

- **Programming:** Start here for code quality, upgrade, and UI asset generation guides.
- **Installation:** Use the installation guide for setting up the app on Android devices.
- **Troubleshooting:** Refer to these documents for resolving build, runtime, and deployment issues.
- **Google Play Store Publication:** Use these guides for creating app assets (icons, splash screens) and the complete publication workflow.
- **Set Up a New Development Notebook:** Use this guide to set up the required tools on a new development machine.

Each document is self-contained and addresses a specific aspect of the app's development or deployment. For more information, click a document title above to open the relevant Markdown file in this folder.

## 📢 Note

For project-wide tools (such as backup scripts), see the `/tools` folder in the project root.
