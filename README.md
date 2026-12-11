# Fraud Prevention and Account Takeover Protection Windows .NET ID OCR, a small integration example

Step up authentication with a face check when a login or payment looks risky.

Fraud Prevention and Account Takeover Protection, built on the FaceOnLive SDK, for Windows (.NET ID OCR) developers who want something concrete to extend.

## Requirements

- .NET SDK
- Windows 10 or Windows 11
- The FaceOnLive ID Card and Passport package

## About this use case

A step-up check should run only when a login or payment looks risky. Decide the risk rule on your backend and open this capture page only when that rule fires.

## Project layout

```
fraud-prevention-sample-windows-id-ocr/
├── README.md
├── .gitignore
├── Program.cs
├── Controllers/VerifyController.cs
├── Services/DocumentReader.cs
├── FraudPreventionAccountTakeover.csproj
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Highlights

- Step-up face verification for risky logins
- Liveness check before high-value payments
- Reducing account takeover from stolen credentials
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows), written in C#
- Includes a browser capture page in `frontend/` and a backend in C#

## Quick start

1. Download the SDK files from [ID-Card-Passport-Recognition-SDK-Windows releases](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows).
4. Start the on-premise SDK service on port 8082, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Flat surfaces and even lighting give cleaner MRZ and OCR reads.

## Security notes

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Related FaceOnLive SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## Contributing

Corrections and small fixes are welcome. For SDK licensing questions, use the contact details in the organization profile.
