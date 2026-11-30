# YUNA Privacy Policy

**Last Updated:** November 30, 2026  
**Effective Date:** November 30, 2026

This Privacy Policy explains how **Code-7** ("we", "us", or "our") handles information when you visit the YUNA website, download or use the YUNA desktop application ("YUNA" or the "Software"), activate a license, or contact us.

YUNA is designed to let you run AI locally on your own Windows device. The information processed depends on the features and services you choose to use.

## 1. Information We Process

### 1.1 License and Device Information

When you activate or verify a YUNA license, the Software communicates with our licensing service. This process may involve your license key, a short derived Device ID, the IP address associated with the request, and activation or verification records.

YUNA sends the derived Device ID for license validation and device binding. Raw hardware identifiers are not transmitted to the licensing service. The Device ID is derived on your device and is intended to identify the installation/device for license validation without sending the underlying hardware identifiers.

For support purposes, YUNA may provide a way to copy the Device ID to your clipboard. This is a local clipboard action; the Device ID is shared with Code-7 only if you choose to send it to us, for example in a support request.

License state is stored locally using Windows DPAPI protection. The licensing service processes the Device ID and other request information needed to validate activations; this Policy does not claim that the server stores an encrypted HWID or an encrypted HWID hash.

### 1.2 Support and Communications

If you contact us, we may process the information you choose to provide, such as your email address, Discord username, license key, purchase reference, device or error details, screenshots, and the contents of your message. We use this information to respond to you, provide support, investigate issues, and protect our services.

Please do not send passwords, payment-card security codes, wallet recovery phrases, or private keys. We do not need them to provide support or verify a purchase.

### 1.3 Website and Technical Logs

When you visit our website or use online licensing features, the relevant hosting or service infrastructure may process technical information such as IP addresses, request timestamps, browser or device information, and error or security logs. These records help operate, maintain, and secure the website and licensing service.

## 2. Information Stored Locally by YUNA

When you use local features, your conversations, memory, settings, prompts, and files may be stored on your own device.

- These local files are not automatically uploaded to Code-7's licensing service.
- Code-7 does not have direct access to your locally stored conversations or files through normal local operation of YUNA.
- License state is stored locally with Windows DPAPI protection.
- Provider credentials and configuration stored in `provider.env` are plain text in YUNA's local application data folder. Anyone or any software with access to your Windows account and those files may be able to read them. Protect your Windows account and device, and do not share this file.
- Approval decisions are recorded in local logs on your device.
- Local data may be accessible to people or software that have access to your Windows account or device. Unless a specific feature says otherwise, do not assume that all local application files are separately encrypted.
- You can manage or delete local data using the controls provided by YUNA, where available, or by managing the relevant files on your device.

Your operating system, backups, antivirus software, or other applications may process local files independently of YUNA.

## 3. Windows Tools and Manual Approval

YUNA includes optional Windows-management tools. Depending on the tool used and the operation requested, these may read, create, modify, move, or delete local files and folders; inspect or manage processes and services; access network configuration information; interact with the Windows Registry; or run supported CMD and PowerShell commands.

These operations are performed locally on the user's Windows device. YUNA presents supported commands and state-changing operations through its in-app approval flow. The user can review the proposed action and explicitly approve or reject it before execution. Approval requests delivered through WebSocket messages are not accepted as authorization. Some read-only operations may not require approval. Certain dangerous operations are blocked by YUNA and cannot be authorized through the approval flow. Windows permissions and User Account Control (UAC) continue to apply; approval in YUNA does not itself grant administrator privileges. YUNA does not send a copy of local files or command output to Code-7's licensing service as part of ordinary license validation.

If the user has selected a cloud AI provider, prompts and other information included in the request or conversation context—including information the user chooses to provide from tool results—may be sent to that provider as described in Section 4. The selected provider's own privacy policy and data practices apply. Users should avoid submitting confidential information to cloud services unless they are comfortable with the provider's terms.

## 4. Third-Party and Cloud Services

YUNA can be used with local AI models. If you choose to connect an external AI provider or cloud API (which may include OpenAI, Anthropic, Google Gemini, DeepSeek, Groq, or another provider supported by your configuration), the prompts and other information needed to fulfil your request may be sent to that provider. Depending on the features you enable, YUNA may also communicate with third-party services for cloud speech recognition or synthesis, translation, news, and web search. Information needed to provide those features—such as text, audio, search terms, or request metadata—may be sent to the relevant service.

Those requests are handled under the selected provider's own terms, privacy policy, and data practices. The provider may process or retain submitted information according to your account, settings, and its policies. Any provider usage fees are separate from the YUNA license.

Review the provider's privacy policy before sending personal, confidential, or sensitive information. Choosing a cloud provider is optional; local AI features can keep their AI processing on your device, subject to the behavior of the model and other services you independently configure.

## 5. How We Use Information

We use information described in this Policy for the following purposes:

- Activating, validating, and managing YUNA licenses;
- Binding a license to its authorized device;
- Detecting and preventing license sharing, key theft, fraud, unauthorized access, and attempts to bypass licensing protections;
- Maintaining the reliability, security, and performance of our website and services;
- Responding to support requests and resolving technical problems;
- Meeting applicable legal obligations and protecting our legal rights.

We do not use local conversations or files stored on your device for advertising or licensing analytics.

## 6. How We Share Information

We do not sell or rent personal information.

We may share limited information only when reasonably necessary:
- With hosting, infrastructure, or service providers that operate the website or licensing service on our behalf;
- With professional advisers or authorities where required by law or necessary to protect rights, safety, and security;
- In connection with investigating suspected fraud, unauthorized license use, or security incidents.

Service providers are permitted to process information only as needed to provide their services or meet applicable obligations. Information submitted to third-party AI, speech, translation, news, or web-search services is governed by the relevant provider's terms and privacy practices, as explained in Section 4.

## 7. Data Retention and Deletion Requests

We retain license and security records for as long as reasonably necessary to operate license validation, maintain device binding, prevent abuse, resolve disputes, and meet legal obligations. Support communications and technical logs are retained for the period reasonably needed for their purposes.

You may request access to, correction of, or deletion of personal information that we control by emailing **hello@yunaai.online** with the subject "YUNA Privacy Request". We may ask for reasonable information to verify that the request relates to you.

Some records may need to be retained where required by law or where reasonably necessary to establish, exercise, or defend legal claims or protect the licensing service. Deleting license/device records may prevent us from validating or restoring the associated activation.

## 8. Security

We use reasonable technical and organizational measures designed to protect information processed by our website and licensing service. For example, locally stored license state is protected using Windows DPAPI. We do not claim that the licensing server stores an encrypted HWID or encrypted HWID hash. We use reasonable safeguards for information handled by our website and licensing service.

No online service, storage system, or transmission method can be guaranteed to be completely secure. We therefore cannot promise absolute security, but we take reasonable steps to reduce the risk of unauthorized access, alteration, or disclosure.

## 9. Children's Privacy

YUNA is not intended for children under 13. If you believe a child under 13 has provided personal information to us, contact **hello@yunaai.online** so we can review the request and take appropriate action.

## 10. International Processing

Our website, hosting, licensing infrastructure, and third-party providers may process information in countries other than the country where you live. Where applicable, we take reasonable steps to ensure that such processing is handled with appropriate safeguards.

## 11. Changes to This Policy

We may update this Privacy Policy as YUNA and its services evolve. The "Last Updated" date at the top indicates when the latest version was published. Where reasonably practicable, we will communicate material changes through an appropriate YUNA or website channel.

## 12. Contact

For privacy questions or requests, contact:

- **Email:** hello@yunaai.online
- **Website:** https://yunaai.online/
- **Discord:** https://discord.gg/ARg6yujhdc

---

**© 2026 Code-7. All rights reserved.**

By downloading, installing, activating, or using YUNA, you acknowledge that you have read and agree to the [Terms of Service](https://github.com/Dril-V000/yuna-AI/blob/main/TOS.md) and this Privacy Policy, to the extent permitted by applicable law.
