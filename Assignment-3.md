# Users are unable to login to the app.
### Root Cause Analysis
1. Problem: Users are unable to login to the app.
The root cause of this problem is that the login form is not validating user input correctly, which is causing errors when users try to submit their information.
The following corrective actions should be taken:
- Update the login form code to properly validate user input.
- Implement additional testing to ensure that the login process is working correctly.
- Provide clear error messages to users when there are issues with their login credentials.

### GQM
1. Goal: Improve the login process for the app to increase customer satisfaction and reduce errors.

   Question: Are users able to complete the login process without errors after the corrective actions have been implemented?

   Metrics:
- Number of error messages generated during the login process.
- Time required to complete the login process.
- Number of users who complete the registration process successfully.

# User’s should be able to make transfers 
### Goals:
- User’s should be able to make transfers between their own accounts. User’s should be able to make transfers with other users. 

### Questions:
- How secure are the transfers? 
- Impact of an incorrect transfer?
- Can they be interrupted or changed during transit? Are the transfers verified upon, during, or before completion? 


### Metrics:
- Frequency of failed transfers
- Amount of funds that can be transferred without higher level verification, number of transfers to the same recipient within a week period.
- Amount of data that can be viewed, edited, or altered during data transfers (should be none) Verify the transfer info on both ends (sender/receiver)  

### Root causes:
- The user wants to be certain that their money is being handled correctly. They want full confidence in the system before trusting it with their savings.
- Required the robustness of security measures to be increased before being comfortable using the software.
![image](https://user-images.githubusercontent.com/86858743/227858577-e1d20ada-89f6-467f-b796-e66557a3b58e.png)


# User should be able to view transaction history for their accounts

### Goals:
- User should be able to view transaction history for their accounts

### Questions:
- How up to date is the transaction history?
- How reliable are the transactions?
- Can a fake transaction be added?
- Can a transaction be removed from the history?

### Metrics:
- Amount of transactions 
- The accuracy of time for each transaction 
- Complete security for each transaction history message
- Multiple copies for each transaction to guarantee accuracy 
### Root causes:
- The user wants confidence that each transaction is properly stored, guaranteeing no extra transactions were added or removed.
- The user wants up to date information for each purpose inducing the time of purchase and amount. 

![fish drawio](https://user-images.githubusercontent.com/86858743/227858696-52fc6397-da7b-4bb1-a8e3-aadea51de6e7.png)

# Have the system be adaptive when it comes to security risks

### Goals:
- Have the system be adaptive when it comes to security risks, such that every login attempt is evaluated in order to create a risk profile.  

### Questions:
- How to determine if a user is high risk?
- How frequently do false positives occur?
- How frequently do false negatives occur?
- What actions should be taken against high risk users?
- How much trust should be afforded to low risk users?

### Metrics:
- Amount of login attempts 
- Error messages 
- User’s previous pattern of behaviour 
- Location and time of day
- New device

### Root causes:
- Users want confidence that malicious login attempts are detected and handled appropriately, in a manner that doesn’t hinder convenience. This allows users to be confident in their security without needing to go through stringent checks at every login. 
![Screenshot 2023-03-26 233705](https://user-images.githubusercontent.com/98192112/227860347-a1b128c2-fc4c-4262-8b17-8798b3efb718.png)

# Online banking following SWIFT

### Goals:
- Implement an online payment feature to allow bank members to pay electronically. The online payment feature must follow the SWIFT banking protocol to be part of the global banking infrastructure and reduce the likelihood of failed transactions

### Questions:
- How long should transactions take?
- What will the availability of this feature be?
- How quick-to-learn will this feature be for new users?
- How secure should the system be?

### Metrics:
- Transactions should typically take less than 5 seconds to perform.
- The system must be available for 99.99% of the time since such features are time critical.
- 90% of new users should be able to make an online payment within 5 minutes while following the official guide.
- The system must have 0 known security exploits or vulnerabilities.



### Root causes:
The existing online payment feature is not up-to-standards. Users have reported an increased rate of failed transactions, the system being unavailable or slow, lack of compatibility with certain banks, and security breaches. Hence the move towards following the global SWIFT standard to stay up-to-date with current technology and communication protocols for increased compatibility.

- Incompatibility: A global infrastructure already exists for banking and is based upon SWIFT. Adopting their protocol, Bank of Atlantis can increase its compatibility
- Security Risk: Bank of Atlantis lacks the high expertise needed to prevent against all known security exploits
- Low System Availability: Lack of failure-proofed infrastructure, such as distributed cloud computing, and slow deployment processes resulting in the system being slow and not always available
- Lack of Standardization: Leads to slow implementation of features as the industry standard is not being followed. This includes inefficient DevOps, poor system integration and testing, and not investing in training new developers


![image](https://user-images.githubusercontent.com/86858743/227864825-5e42ca72-6daa-4e90-a1c1-8fe16dbd5916.png)




