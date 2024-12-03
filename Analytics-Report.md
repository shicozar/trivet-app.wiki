# **Analytics Report**

## **1. Google Analytics**

This report summarizes the implementation of Google Analytics using both client-side and server-side options for monitoring user interaction and backend processes in the Travel App.

---

### **1.1 Metric 1: API Requests**

#### **1.1.a: Graph/Plot**  
The API request graph shows the activity of API calls in the Travel App.

![API Requests Graph](https://github.com/user-attachments/assets/f2d5abac-02f7-4a0b-b1ef-32b852719973)

#### **1.1.b: Trends Interpretation**  
- The spikes in the graph indicate periods of high user activity and API interaction.
- For example, a spike on December 3rd could suggest increased app usage during peak hours or following a promotional campaign.
- This metric helps assess backend performance and identify peak usage times.

#### **1.1.c: Limitations**  
- The graph does not differentiate between API endpoints, which could obscure specific endpoint performance analysis.
- Data might not account for retries or failed requests, potentially leading to inaccurate assumptions.

#### **1.1.d: Recommendations**  
- Enable detailed API tracking by endpoint to pinpoint performance bottlenecks.
- Use Cloud Monitoring to set up alerts for unusual API usage patterns.

---

### **1.2 Metric 2: Firestore Reads/Writes**

#### **1.2.a: Graph/Plot**  
The Firestore dashboard indicates a spike in write activity, correlating with user interactions in the Travel App.

![Firestore Reads and Writes](https://github.com/user-attachments/assets/be76ae84-19f2-410b-a2d1-26cfcebc8cf9)

#### **1.2.b: Trends Interpretation**  
- Higher write counts suggest data uploads from users, such as photo uploads or profile updates.
- A spike on December 3rd correlates with user actions, possibly triggered by a feature release or an app update.
- Monitoring these trends ensures optimal database performance and user experience.

#### **1.2.c: Limitations**  
- Without detailed query information, identifying which user actions contribute most to the writes is challenging.
- The graph does not distinguish between read and write performance under load.

#### **1.2.d: Recommendations**  
- Use Firestore’s built-in query monitoring to analyze the most expensive reads/writes.
- Optimize database indexing to improve read and write speeds during high demand.

---

### **1.3 Metric 3: API Latency**

#### **1.3.a: Graph/Plot**  
Latency graphs for APIs such as Cloud Vision and Places API show consistent latency performance.

![API Latency Graph](https://github.com/user-attachments/assets/c07a987b-61bd-4b6b-8615-6e35dc22563c)

#### **1.3.b: Trends Interpretation**  
- Stable latency indicates well-optimized API usage.
- Occasional spikes in latency may suggest moments of high demand or backend strain.
- The 95th percentile latency indicates how performance is maintained during peak usage.

#### **1.3.c: Limitations**  
- Latency alone does not provide insights into error rates or failed requests.
- API usage patterns are not detailed, limiting deeper analysis.

#### **1.3.d: Recommendations**  
- Implement retries and caching mechanisms to handle latency spikes.
- Monitor error rates alongside latency for a complete performance view.

---

## **2. Conclusion**

The integration of Google Analytics provides valuable insights into app performance and user behavior. By addressing the identified limitations and implementing the recommendations, the app can further optimize its user experience and backend efficiency.

---

## **3. Future Work**

- Integrate BigQuery for advanced analytics and custom reporting.
- Use Google Data Studio to create interactive dashboards for stakeholders.
- Conduct A/B testing to validate optimizations and track user behavior changes.
