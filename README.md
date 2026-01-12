## Dataset Choice and Explanation

### Overview

This project uses the **Amazon Sales Dataset**, a comprehensive transactional dataset that represents product sales across multiple categories and regions. It provides a realistic snapshot of Amazon’s operational data, enabling in-depth analysis of customer behavior, sales performance, and fulfillment efficiency.

The dataset includes:

- Order identifiers and transaction dates  
- Order status (Delivered, Cancelled, Returned)  
- Fulfillment method (Fulfilled by Amazon or Merchant)  
- Product category  
- Order amount and quantity  
- Delivery location (city, state, country)  
- Business-to-business (B2B) indicators  
- Transaction currency  

These variables allow for both descriptive analytics and predictive modeling across multiple business dimensions.

---

Models used:

- Logistic Regression – for baseline sentiment classification of product reviews
- Random Forest Classifier – for improved sentiment prediction using enhanced feature sets
- TF-IDF Vectorization – for transforming review text into numerical features
- Standard preprocessing pipelines for numerical and categorical marketing features

---

### Data Source

The dataset was obtained from **Kaggle**, a reputable open platform for data and analytics resources.

**Source:** Amazon Sales Dataset  
**Link:** https://www.kaggle.com/datasets/karkavelrajaj/amazon-sales-dataset  

Although anonymized, the dataset closely mirrors real-world Amazon transactional and operational data, making it highly suitable for analytical experimentation and machine learning research.


---

### Key Analytical Opportunities

The dataset enables exploration of:

- Sales trends and seasonal patterns for demand forecasting  
- Customer and regional segmentation based on purchasing behavior  
- Prediction of order cancellations and returns using classification models  
- Performance comparison of fulfillment methods  
- Profitability analysis across product categories  

These analyses support data-driven decision making and provide valuable insight into Amazon’s sales and logistics operations.
