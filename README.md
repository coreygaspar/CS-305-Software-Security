# CS-305-Software-Security

### **Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?**

The client, Artemis Financial, is a consulting company that develops personalized financial plans for its customers. Artemis Financial was looking to modernize its operations by strengthening the security of their web application, which handles sensitive client data. Specifically for this project, Artemis Financial wanted me to implement a file verification step using a checksum to ensure secure communication and data integrity. My task was to update their existing software to include these security features, while following secure coding practices throughout the entire development process.

---

### **What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?**

After running the dependency check, I noticed that there were a significant number of vulnerabilities in the application. To fix this, I manually reviewed the pom.xml file where all of my projects dependencies were listed and reviewed the version numbers for each library. I noticed that the Spring Boot framework was very outdated (2.2.4.RELEASE, released on January 20, 2020). So, I updated it to the most recent release (3.5.4) and ran the dependency check again. Once the dependency check ran, I saw that there were no vulnerabilities listed. 

I did well in manually reviewing my code, identifying the issues, and applying the correct fix to eliminate them. It's important to code securely because even one vulnerability could break your application, or worse, could expose sensitive information. In the case of Artemis Financial, that sensitive data is client information ranging from personal information (names, phone numbers, addresses, etc.) to financial information (social security numbers, bank account numbers, etc.). Exposure of sensitive data could lead to things like financial loss or even damage to a company's reputation. Strong software security contributes to a company's overall well-being by protecting client trust, ensuring compliance, and helping a company operate smoothly.

---

### **Which part of the vulnerability assessment was challenging or helpful to you?**

The most challenging part about the vulnerability assessment that I had to carefully review the pom.xml file to ensure that all dependencies and libraries were up-to-date. I also had to make sure that the dependency versions were compatible with my project. Other than those challenges, this assessment was very helpful. This process taught me how to systematically look for vulnerabilities in my project and find fixes for them. It showed me that even little things like an outdated dependency can have a big impact on the security of an application. By identifying outdated dependencies like Spring Boot an updating them to newer versions, I was able to remove vulnerabilities, making the application more secure.

---

### **How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?**

I increased layers of security in mutliple ways. First, I updated the outdated Spring Boot framework and made sure that all dependencies and libraries were up-to-date, eliminating all known vulnerabilities from my project. Next, I implemented HTTPS by using the Java keytool to generate a self-signed certificate, which was used to encrypt the communication between the client and the server. Next, I added a checksum route (/hash) using the SHA-256 algorithm to ensure that the static data being stored in my project hasn't been changed during transfer. This added another layer of security on top of HTTPS, protecting both the data and the application itself from potential attacks.

In the future, I would use tools like the OWASP Maven Dependency Check to assess vulnerabilities and decide which mitigation techniques to use. In addition to dependency checks, I would also use code analyzers to find potential vulnerabilities within my code. I would also take advantage of the CVE Database to view more details about certain vulnerabilities and mitigation recommendations.

---

### **How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?**

I made certain the code and application

### **What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?**

### **Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?**
