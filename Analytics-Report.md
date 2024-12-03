# **Analytics Report**

## **1. Google Analytics**

This report summarizes the implementation of Google Analytics using both client-side and server-side options for monitoring user interaction and backend processes in the Travel App.

---

### **1.1 Metric 1: API Requests**

#### **1.1.a: Graph/Plot**  
The API request graph shows the activity of API calls in the Travel App.
![IMG-20241203-WA0008](https://github.com/user-attachments/assets/f2d5abac-02f7-4a0b-b1ef-32b852719973)

![API Requests Graph]

#### **1.1.b: Trends Interpretation**  
The spikes in the graph indicate periods of high user activity and API interaction. This metric is crucial to measure the app's performance and backend load.

#### **1.1.c: Limitations**  
The graph does not differentiate between API endpoints, which could obscure specific endpoint performance analysis.

---

### **1.2 Metric 2: Firestore Reads/Writes**

#### **1.2.a: Graph/Plot**  
The Firestore dashboard indicates a spike in write activity, correlating with user interactions in the Travel App.


![IMG-20241203-WA0005](https://github.com/user-attachments/assets/be76ae84-19f2-410b-a2d1-26cfcebc8cf9)
![Firestore Reads and Writes]

#### **1.2.b: Trends Interpretation**  
Higher write counts suggest data uploads from users, such as photo uploads or profile updates. Monitoring these trends ensures optimal database performance.

#### **1.2.c: Limitations**  
Without detailed query information, identifying which actions contribute most to the writes is challenging.

---

### **1.3 Metric 3: API Latency**

#### **1.3.a: Graph/Plot**  
Latency graphs for APIs such as Cloud Vision and Places API show consistent latency performance.
![IMG-20241203-WA0009](https://github.com/user-attachments/assets/c07a987b-61bd-4b6b-8615-6e35dc22563c)

![API Latency Graph]

#### **1.3.b: Trends Interpretation**  
Stable latency indicates well-optimized API usage. Variability in latency may suggest periods of high demand or server strain.

#### **1.3.c: Limitations**  
Latency alone does not provide insights into error rates or specific usage patterns. Combining it with other metrics can enhance understanding.
