# Root Cause Analysis

## **Problem 1**
Users are unable to login to the app. The root cause of this problem is that the login form is not validating user input correctly, which is causing errors when users try to submit their information. The following corrective actions should be taken:
- Update the login form code to properly validate user input.
- Implement additional testing to ensure that the login process is working correctly.
- Provide clear error messages to users when there are issues with their login credentials.

## **Problem 2**
Users are unable to send e-transfers. The root cause of this problem is that the network infrastructure and security protocols are not properly configured. The following corrective actions should be taken:
- Increase the robustness of security measures.

### Cause-and-Effect Diagram
![image](https://user-images.githubusercontent.com/86858743/227858577-e1d20ada-89f6-467f-b796-e66557a3b58e.png)

## **Problem 3**
Users are unable to view their transaction histories. The root cause of this problem is that the database infrastructure and network protocols are not properly configured. The following corrective actions should be taken:
- Ensure that all data is backed up regularly to prevent data loss in case of a future database malfunction.
- Implement a monitoring system to detect any future issues with the database and address them proactively.

### Cause-and-Effect Diagram
![fish drawio](https://user-images.githubusercontent.com/86858743/227858696-52fc6397-da7b-4bb1-a8e3-aadea51de6e7.png)

## **Problem 4**
The application is using weak security measures. The root cause of this problem is inadequate security testing. The following corrective actions should be taken:
- Evaluate very login attempt in order to create a risk profile.
- Improve testing measures and employ multiple types of testing. (Unit, branch, mock, etc.)

### Cause-and-Effect Diagram
![Screenshot 2023-03-26 233705](https://user-images.githubusercontent.com/98192112/227860347-a1b128c2-fc4c-4262-8b17-8798b3efb718.png)

## **Problem 5**
The existing online payment feature is not up-to-standards. Users have reported an increased rate of failed transactions, the system being unavailable or slow, lack of compatibility with certain banks, and security breaches. The root causes of this issue are that our organization is not following standard transaction protocols and lacks security awareness and training. The following corrective actions should be taken:
- Implement according to the global SWIFT standard to stay up-to-date with current technology and communication protocols for increased compatibility.

### Cause-and-Effect Diagram
![image](https://user-images.githubusercontent.com/86858743/227864825-5e42ca72-6daa-4e90-a1c1-8fe16dbd5916.png)


# The Goal Question Method (GQM) Approach

## **Goal 1**
Improve the login process for the app to increase customer satisfaction and reduce errors.

### Question:
Are users able to complete the login process without errors after the corrective actions have been implemented?

### Metrics:
- Number of error messages generated during the login process.
- Time required to complete the login process.
- Number of users who complete the registration process successfully.

## **Goal 2**
Implement the required functionality for users to be able to send and receive e-transfers.

### Questions:
- How secure are the e-transfers? 
- What is the impact of an e-transfer that is entered incorrectly and then sent?
- Can an e-transfer be intercepted or changed during transmission? Are the transfers verified before, during, or after completion? 

### Metrics:
- Frequency of failed transfers.
- Amount of funds that can be transferred without higher level verification.
- Number of transfers to the same recipient within a one week period.
- Whether data that can be viewed, edited, or altered during data transfers (Verify the transfer info on both ends).

## **Goal 3**
Implement the required functionality for users to view transaction history for their accounts.

### Questions:
- How often does the transaction history update?
- How accurate is the transaction information?
- Can a falsified transaction be injected?
- Can a transaction be removed from the transaction history?

### Metrics:
- Number of transactions.
- The accuracy of time for each transaction.
- Complete security for each transaction history message.
- Multiple copies for each transaction to guarantee accuracy.

## **Goal 4**
Apply software self-adaptation to improve security measures.

### Questions:
- How to determine if a user is high risk?
- How frequently do false positives occur?
- How frequently do false negatives occur?
- What actions should be taken against high risk users?
- How much trust should be afforded to low risk users?

### Metrics:
- Number of login attempts.
- Error messages.
- User’s previous pattern of behavior. 
- Location and time of day.
- Whether the device is new or recognized.

## **Goal 5**
Using the SWIFT protocol for financial messages, implement an online payment feature to allow users to pay electronically.

### Questions:
- How long do transactions take?
- What will the availability of this feature be?
- How quick-to-learn will this feature be for new users?
- How secure should the system be?

### Metrics:
- Reduced likelihood of failed transactions.
- Transactions should typically take less than 5 seconds to perform.
- The system must be available for 99.99% of the time since such features are time critical.
- 90% of new users should be able to make an online payment within 5 minutes while following the official guide.
- The system must have 0 known security exploits or vulnerabilities.






