# Fashion E-commerce Website using ReactJS and Machine Learning

## 📌 Project Description
This is a **fashion sales website** that helps users shop more conveniently.  
The highlight of the website is the integration of **machine learning** to recognize emotions from customer reviews, improving interaction and communication with users.  

- **Frontend:** ReactJS  
- **Backend:** Django  
- **Database:** PostgreSQL  
- **Machine Learning:** Python (Naive Bayes algorithm for sentiment analysis)  

---

## ⚙️ Installation

### Environment
To ensure stable operation, the following tools and environments are recommended:

- **Operating system:**  
  - Windows 10 64-bit (local development)  
  - Ubuntu 20.04 (server deployment)  

- **Programming languages:**  
  - Python 3.x (backend, data processing, API, machine learning)  
  - JavaScript (ReactJS frontend)  

- **Frameworks and libraries:**  
  - Backend: Django  
  - Frontend: ReactJS  
  - Database: PostgreSQL  

- **Supporting tools:**  
  - Visual Studio Code, PyCharm (development)  
  - Git/GitHub (version control)  

### Installation Steps

#### 1. Backend setup
Go to the `backend` folder and create a virtual environment:
```bash
python -m venv venv
```

Activate the environment and install dependencies:
```bash
source venv/bin/activate
pip install -r requirements.txt
```

#### 2. Frontend setup
Go to the `frontend` folder and install required packages:
```bash
npm install
```

#### 3. Database setup
- Create a database named **nexcart_db**  
- Import sample data from `database.sql`  

#### 4. Run backend (API + machine learning service)
```bash
source venv/bin/activate
python manage.py runserver
```

- Backend runs at: [http://localhost:8000/api/](http://localhost:8000/api/)  

#### 5. Run frontend
```bash
npm run dev
```

- Website runs at: [http://localhost:3000](http://localhost:3000)  

---

## 🚀 Features

### Admin
- User Management (Add, Edit, Delete users)  
- Invoice Management (Approve orders, Delete orders)  
- Product Management (Add, Edit, Delete products)  
- Statistics: Revenue, Reviews (Positive, Negative, Neutral)  

### User
- View product list  
- Add products to cart  
- Place orders & Checkout  
- Rate products (Comments, Stars)  
- Add products to wishlist  

---

## 📊 Tech Stack
- **Frontend:** ReactJS  
- **Backend:** Django  
- **Database:** PostgreSQL  
- **Machine Learning:** Python (Naive Bayes)  
- **Version Control:** Git/GitHub  

---

## 🤝 Contributing
Contributions are welcome!  
1. Fork the project  
2. Create your feature branch (`git checkout -b feature/YourFeature`)  
3. Commit your changes (`git commit -m 'Add some feature'`)  
4. Push to the branch (`git push origin feature/YourFeature`)  
5. Open a Pull Request  

---


