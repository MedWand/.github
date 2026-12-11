# MedWand Developer Suite Center

Welcome to the MedWand Developer Suite Documentation and Support Center.

The MedWand Software Development Kit (MWSDK) enables third-party developers and enterprise organizations to integrate the MedWand medical device directly into their own software applications.

The Developer Suite provides platform-specific libraries, sample applications and technical documentation for integrating device connectivity, clinical measurements, medical imaging, audio and device management.

## Developer Licensing

The MedWand SDK is commercially licensed through an Enterprise License Subscription.

Access to public sample application source code does not grant a license to use the MedWand SDK.

To obtain your developer license or discuss enterprise licensing requirements, please [contact a MedWand representative](https://medwand.com/Index#Contact).

## Select Your Development Platform

### Windows

Develop native Windows desktop applications using C# and .NET.

- Sample application: Windows Presentation Foundation (WPF)
- Development environment: Visual Studio
- Package distribution: NuGet
- SDK package: `MWSDK.Wpf`

[Sample Application and Documentation](https://github.com/MedWand/Developer-Suite-Windows)

[MedWand NuGet Packages](https://www.nuget.org/packages?q=MWSDK)

### Android

Develop native Android applications with direct MedWand device connectivity.

- Sample application: Kotlin and Jetpack Compose
- Development environment: Android Studio
- Package management: Gradle
- SDK package: `com.medwand:mwsdk`

[Sample Application and Documentation](https://github.com/MedWand/Developer-Suite-Android)

### iPadOS

Develop native iPad applications with integrated MedWand device communication.

- Sample application: SwiftUI
- Development environment: Xcode
- SDK distribution: Swift Package Manager and XCFramework
- Device communication: DriverKit

Apple Developer account configuration and appropriate DriverKit entitlements are required.

[Sample Application and Documentation](https://github.com/MedWand/Developer-Suite-iPadOS)

### JavaScript

Integrate MedWand device connectivity into compatible browser-based applications.

- Development language: JavaScript
- Package distribution: npm
- Device communication: Web Serial
- SDK package: `@medwand/mwsdk-javascript`

Requires a compatible browser, such as Google Chrome or Microsoft Edge, with Web Serial support.

[Sample Application and Documentation](https://github.com/MedWand/Developer-Suite-Javascript)

[npm Package](https://www.npmjs.com/package/@medwand/mwsdk-javascript)

### JavaScript Remote

Integrate remote MedWand ECG data visualization into browser-based applications.

- Development language: JavaScript
- Package distribution: npm
- Live ECG rendering
- Complete ECG strip rendering
- SDK package: `@medwand/mwsdk-javascript-remote`

[Sample Application and Documentation](https://github.com/MedWand/Developer-Suite-Javascript-Remote)

[npm Package](https://www.npmjs.com/package/@medwand/mwsdk-javascript-remote)

## Clinical Sensor Integration

Platform-specific SDK capabilities include:

- Thermometer measurements
- Pulse oximetry and pulse rate measurements
- Digital stethoscope monitoring and recording
- ECG monitoring and recording
- Otoscope image capture
- Dermatoscope image capture
- Device connection and initialization
- Device state and error handling
- Firmware version management and updates

Review the documentation for your selected platform to determine supported capabilities, hardware requirements and configuration options.

## Getting Started

1. Select your target development platform.
2. Obtain a MedWand SDK license and required licensing information, where applicable.
3. Download or clone the corresponding sample application from GitHub.
4. Install the required SDK packages and development dependencies.
5. Configure the sample application according to the repository documentation.
6. Connect your MedWand device and run the sample application.
7. Review the demonstrated SDK integration workflows and begin integrating the SDK into your own application.

## SDK Versions and Updates

Refer to the corresponding GitHub repository and package distribution service for platform-specific SDK versions, release information, installation requirements and sample application updates.

## Developer Resources and Support

**GitHub**

Access MedWand developer repositories, sample application source code and platform-specific documentation.

[MedWand GitHub Developer Repositories](https://github.com/MedWand)

**Technical Support**

For SDK integration questions and technical assistance, please visit the MedWand Support Center.

[MedWand Support Center](https://support.medwand.com/)

**Enterprise Licensing**

For developer licensing, commercial integration and enterprise partnership opportunities, please contact a MedWand representative.

[Contact MedWand](https://medwand.com/)
