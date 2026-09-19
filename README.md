<h1>Microsoft Purview Communication Compliance – Insider Risk Detection for Exchange Online & Microsoft Teams</h1>

 </h2>

<h2>Description</h2>
A hands on Microsoft 365 security engineering project that designs, deploys, and validates a Microsoft Purview Communication Compliance policy to detect money laundering and threatening (violence/intimidation) communications across Exchange Online and Microsoft Teams, with least privilege reviewer access and 100% content coverage. Detection was proven end to end with live Teams messages that generated real alerts.</p>
<br />

<p>1. Insert Architecture Diagram Here </p>

<h2>Project Overview</h2>

<h2>Executive Summary</h2>
This project demonstrates the design, implementation, and validation of a Microsoft Purview Communication Compliance policy that detects high risk insider communications, specifically money laundering and threatening behaviour, across Exchange Online and Microsoft Teams. The solution uses Microsoft’s built in trainable classifiers to identify risky content, applies the policy across all users while excluding the reviewer to avoid conflicts of interest, and enforces 100% review coverage so that no in scope communication is missed. Access for the investigating user is granted through a least privilege role group rather than broad administrative rights. Detection was verified end to end: two seeded Teams messages triggered accurate, classifier labelled alerts in the Purview portal.</p>

The project replaces the assumption that "email and chat are private and unmonitored" with a governed, auditable, policy driven insider risk control that maps directly to enterprise regulatory obligations including financial crime, workplace safety, and conduct monitoring.<br />



<h2>The Problem Statement</h2>
<p> Modern organisations conduct the majority of their internal and external communication through Exchange Online and Microsoft Teams. Without a communication monitoring control in place, several compliance and security risks can go undetected:</p>

- **No detection of financial crime language:** Money laundering, collusion or fund obfuscation discussions can occur without automated flagging.<br>
- **No detection of threatening or harassing communications:** Intimidation, coercion or violent messages can create legal, HR and duty of care risks.<br>
- **No auditable review workflow:** Even where concerns are raised, there may be no consistent and evidenced process to triage, escalate and resolve them.<br>
- **Overprivileged investigators:** Granting a reviewer full compliance administrator rights conflicts with the principle of least privilege and increases the attack and insider risk surface.<br>
- **Reviewer conflict of interest:** If the person reviewing alerts is themselves within the scope of the policy, the monitoring control can be compromised.<br>
- **Partial coverage:** Sampling only a percentage of content leaves gaps that a determined bad actor could exploit.


<h2>The Solution</h2>
<p> This project implements a customised Communication Compliance policy in Microsoft Purview that:</p>

- Detects all communication risks matching the Money laundering and Threat trainable classifiers across Exchange Online and Microsoft Teams.<br>
- Applies to all users in the organisation, with the reviewer, Joni Sherman, explicitly placed in Excluded users to remove the conflict of interest.<br>
- Assigns Joni Sherman as the policy reviewer, ensuring flagged communications are routed to a defined owner for triage.<br>
- Grants Joni Sherman investigative access through the Communication Compliance Investigators role group, providing a least privilege scope limited to Communication Compliance functions rather than global compliance administration.<br>
- Monitors Inbound, Outbound and Internal communication directions for complete directional coverage.<br>
- Sets the review percentage to 100%, ensuring all content within scope is evaluated, which is a core requirement of the brief.<br>
- Enables email blast filtering to suppress bulk email noise and keep the reviewer focused on genuine signals.</p>

The result is a repeatable and defensible insider risk detection control that was validated with live data.<br>


<h2>Architecture & Design</h2>
</p>

**Architecture Diagram:**
</p>

Communication sources (Exchange and Teams, all users) are evaluated against the Money laundering and Threat trainable classifiers. Matches feed the scoped Communication Compliance policy (100% review, email blast filtering), which generates classifier labelled alerts routed to the least privilege reviewer, Joni Sherman.</p>







<p>1. The first step involved logging into my Ubuntu Virtual Machine using VirtualBox. This provided the necessary environment for setting up GoPhish.</p>

<p>2. Next, I downloaded the latest version of Gophish from the official GitHub repository and then confirmed the installation of the Gophish package in my directory using the ls command.</p>

<p>3. After confirming the package, I installed the unzip utility and unzipped the GoPhish package to access its contents.</p>

<p>4. Using Nano, I edited the config.json file to set the listening URL, which is crucial for configuring the Gophish server.</p>

<p>5. I changed the permissions to make the file readable, writable, and executable by all users, ensuring it could be properly executed.</p>

<p>6. Ran the Gophish executable file to start the application.</p>

<p>7. Moved into the Gophish directory to ensure all commands were executed in the correct location.</p>

<p>8. Finally, I started the Gophish server to begin the setup.</p>


<h2>Part 1: Setting Up the Environment</h2>
<br />


<p>1. The first step involved logging into my Ubuntu Virtual Machine using VirtualBox. This provided the necessary environment for setting up GoPhish.</p>

<p>2. Next, I downloaded the latest version of Gophish from the official GitHub repository and then confirmed the installation of the Gophish package in my directory using the ls command.</p>

<p>3. After confirming the package, I installed the unzip utility and unzipped the GoPhish package to access its contents.</p>

<p>4. Using Nano, I edited the config.json file to set the listening URL, which is crucial for configuring the Gophish server.</p>

<p>5. I changed the permissions to make the file readable, writable, and executable by all users, ensuring it could be properly executed.</p>

<p>6. Ran the Gophish executable file to start the application.</p>

<p>7. Moved into the Gophish directory to ensure all commands were executed in the correct location.</p>

<p>8. Finally, I started the Gophish server to begin the setup.</p>



<h2>Part 1: Setting Up the Environment</h2>
<br />


<p>1. The first step involved logging into my Ubuntu Virtual Machine using VirtualBox. This provided the necessary environment for setting up GoPhish.</p>

<p>2. Next, I downloaded the latest version of Gophish from the official GitHub repository and then confirmed the installation of the Gophish package in my directory using the ls command.</p>

<p>3. After confirming the package, I installed the unzip utility and unzipped the GoPhish package to access its contents.</p>

<p>4. Using Nano, I edited the config.json file to set the listening URL, which is crucial for configuring the Gophish server.</p>

<p>5. I changed the permissions to make the file readable, writable, and executable by all users, ensuring it could be properly executed.</p>

<p>6. Ran the Gophish executable file to start the application.</p>

<p>7. Moved into the Gophish directory to ensure all commands were executed in the correct location.</p>

<p>8. Finally, I started the Gophish server to begin the setup.</p>



<h2>Part 1: Setting Up the Environment</h2>
<br />


<p>1. The first step involved logging into my Ubuntu Virtual Machine using VirtualBox. This provided the necessary environment for setting up GoPhish.</p>

<p>2. Next, I downloaded the latest version of Gophish from the official GitHub repository and then confirmed the installation of the Gophish package in my directory using the ls command.</p>

<p>3. After confirming the package, I installed the unzip utility and unzipped the GoPhish package to access its contents.</p>

<p>4. Using Nano, I edited the config.json file to set the listening URL, which is crucial for configuring the Gophish server.</p>

<p>5. I changed the permissions to make the file readable, writable, and executable by all users, ensuring it could be properly executed.</p>

<p>6. Ran the Gophish executable file to start the application.</p>

<p>7. Moved into the Gophish directory to ensure all commands were executed in the correct location.</p>

<p>8. Finally, I started the Gophish server to begin the setup.</p>



