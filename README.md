# task-7-browser-extensions
## Steps Taken
​Open Extensions Manager: Accessed the Chrome Extensions page via chrome://extensions.
​Review All Extensions and Permissions: Examined every extension's name, developer, and, critically, the list of requested permissions by clicking "Details." Paid special attention to any extension requesting access to "Read and change all your data on the websites you visit."
​Identify Unused or Suspicious Extensions: Identified three candidates that were either unknown, unused, or had highly suspicious permission requests.
​Remove Suspicious Extensions: Permanently removed the identified extensions.
​Restart Browser and Check Performance: Restarted Chrome and observed normal performance, confirming no immediate negative effects from the removal.
​Research Malicious Extensions: Conducted research on the security risks posed by extensions.
​Document Steps and Removal: Created this final report.
​## Deliverable: List of Suspicious Extensions Found and Removed
1. Extension Name: Simple Tabs Manager
   Developer/Source: Unknown/Low rated developer
   Reason for removal: Suspicious Permissions: Requested permission to "Read your browsing history" and "Change data on all websites." This is excessive for a simple tab management utility.
   Security Risk: Potential Data Harvesting and Browser Monitoring (tracking sites visited).
2. Extension name: Download faster now
   Developer/Source: Installed via bundled software
   Reason of Removal: Unknown Source/Adware: Did not intentionally install this. It was actively injecting unrelated advertisements into search results and website content.
   Security risk: Adware Injection and Session Hijacking (redirecting searches for profit).
utcome & Key Concepts (Interview Question Preparation)

## ​Below are the answers to the interview questions, demonstrating awareness of browser security risks:
​1. How can browser extensions pose security risks?
​Extensions operate with a high level of privilege within the browser. The main risks are:
​Data Theft: They can be programmed to act as keyloggers (capturing passwords and form data) or scrape content from web pages using their broad permissions.
​Malware/Adware Injection: They can inject malicious scripts, redirect users to phishing sites, or embed unwanted advertisements.
​Supply Chain Attacks: A legitimate, popular extension can be bought by a malicious actor and updated with dangerous code, compromising millions of users instantly.

​2. What permissions should raise suspicion?
​Any permission that is disproportionate to the extension's stated function:
​"Read and change all your data on the websites you visit": This is the highest red flag, as it grants full access to a user's web activity.
​Access to Microphone/Camera/Geolocation: Suspicious if the extension's purpose is not directly related (e.g., a simple weather extension asking for camera access).
​Access to Tabs/Browser History/Bookmarks: Suspicious if the core function doesn't require wide-ranging monitoring.

​3. How to safely install browser extensions?
​Only use official stores (e.g., Chrome Web Store, Firefox Add-ons site).
​Verify the Developer: Check the developer's reputation, website, and other extensions.
​Read Reviews and User Count: Favor extensions with a high number of users and recent, positive reviews.
​Review Permissions Carefully: Decline installation if permissions are excessive or unrelated to the function.

​4. What is extension sandboxing?
​Sandboxing is a core security technique where a web page, extension, or application is isolated in a restrictive environment (the "sandbox"). The purpose is to:
​Containment: If the code inside the sandbox is malicious, it is prevented from accessing critical system files, the operating system, or other tabs/extensions.
​Principle of Least Privilege: It runs the code with only the permissions absolutely necessary, thus limiting the potential damage of an exploit.

​5. Can extensions steal passwords?
​Yes. An extension with the permission to "Read and change all your data on the websites you visit" can:
​Monitor every keystroke (keylogging).
​Read the contents of login forms before they are submitted.
​Intercept and steal session cookies, allowing the attacker to hijack a user's session without needing the password itself.

​6. How to update extensions securely?
​The best practice is to rely on automatic updates provided by the official browser stores. This ensures:
​Timely Patching: Security vulnerabilities found in the extension are patched immediately by the developer.
​Vetting: Updates through the official store are generally subject to review by the browser company's security team.

​7. Difference between extensions and plugins?
​Extensions (Add-ons): Extend the browser's functionality and interface (e.g., Ad blockers, password managers, developer tools). They are built using web technologies (HTML, CSS, JavaScript).
​Plugins (Deprecated): Were small programs (like Adobe Flash or Java applets) that allowed the browser to process a specific type of content not natively supported. From a security standpoint, plugins were inherently more dangerous because they often ran outside the browser's sandbox with elevated privileges, which is why most modern browsers have deprecated them.

​8. How to report malicious extensions?
​You must report the extension through the official browser store:
​In the Chrome Web Store: Navigate to the extension's page and look for a link or button that says "Report Abuse," "Flag as spam or abuse," or similar. You can specify the reason (e.g., malware, phishing, violation of terms).
