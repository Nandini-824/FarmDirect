# 🌾 FarmDirect – Smart Farmer-to-Consumer Marketplace

### Empowering Farmers. Connecting Consumers.

A smart digital marketplace connecting farmers directly with consumers, promoting transparent pricing, easy crop discovery, and better agricultural market accessibility.

\<p align="center">   \<a href="[https://farmdirectv1.vercel.app/](https://farmdirectv1.vercel.app/)">     \<img src="[https://img.shields.io/badge/Live%20Website-Visit%20FarmDirect-15803D?style=for-the-badge&logo=vercel&logoColor=white](https://img.shields.io/badge/Live%20Website-Visit%20FarmDirect-15803D?style=for-the-badge\&logo=vercel\&logoColor=white)" alt="Live Website"/>   \</a> \</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/React-Frontend-61DAFB?style=flat-square&logo=react&logoColor=black](https://img.shields.io/badge/React-Frontend-61DAFB?style=flat-square\&logo=react\&logoColor=black)"/>
&#x20; \<img src="[https://img.shields.io/badge/Firebase-Backend-FFCA28?style=flat-square&logo=firebase&logoColor=black](https://img.shields.io/badge/Firebase-Backend-FFCA28?style=flat-square\&logo=firebase\&logoColor=black)"/>
&#x20; \<img src="[https://img.shields.io/badge/Cloudinary-Image%20Management-3448C5?style=flat-square&logo=cloudinary&logoColor=white](https://img.shields.io/badge/Cloudinary-Image%20Management-3448C5?style=flat-square\&logo=cloudinary\&logoColor=white)"/>
&#x20; \<img src="[https://img.shields.io/badge/Vercel-Deployed-black?style=flat-square&logo=vercel](https://img.shields.io/badge/Vercel-Deployed-black?style=flat-square\&logo=vercel)"/>
\</p>

---

## 🌐 Live Application

🚀 **Experience FarmDirect:** [Visit Live Website](https://farmdirectv1.vercel.app/)

---

## 📌 About the Project

FarmDirect is a web-based agricultural marketplace developed to bridge the gap between farmers and consumers by enabling direct interaction without unnecessary intermediaries.

Traditional agricultural supply chains often involve multiple middlemen, which can reduce farmers' earnings while increasing the prices paid by consumers.

FarmDirect addresses these challenges by providing a digital platform where farmers can showcase their agricultural products, manage crop listings, and connect directly with potential buyers.

Consumers can explore available crops, compare prices, view farmer information, and contact farmers.

The platform also provides access to agricultural government schemes and official resources, helping users stay informed about available opportunities and benefits.

## 🎯 Project Objectives

- Enable direct interaction between farmers and consumers.
- Reduce dependency on unnecessary intermediaries.
- Promote transparent agricultural pricing.
- Provide an accessible online marketplace for agricultural products.
- Simplify crop listing and management.
- Improve awareness of government agricultural schemes.
- Encourage digital transformation in the agricultural sector.

---

## ✨ Key Features

### 👨‍🌾 Farmer Module

- Farmer registration and login.
- Dedicated farmer dashboard.
- Profile management.
- Add, edit, and delete crop listings.
- Upload crop images.
- Manage crop prices, quantities, and locations.
- View marketplace listings.
- Access government agricultural schemes.
- View agricultural market price information.

### 🛒 Consumer Module

- Consumer registration and login.
- Dedicated consumer dashboard.
- Browse available agricultural products.
- Search and explore crop listings.
- View detailed crop information.
- View farmer details.
- Contact farmers directly.
- Place orders using Cash on Delivery (COD).
- Access government agricultural schemes.

### 🌱 Additional Features

- Firebase-based user authentication.
- Role-based access and protected routes.
- Cloud-based image upload and optimization.
- Responsive and user-friendly interface.
- Government scheme information and official links.
- Search and filtering functionality.
- User notifications and feedback.
- Direct farmer-to-consumer marketplace.

---

## 🛠️ Technology Stack

| Technology              | Purpose                           |
| :---------------------- | :-------------------------------- |
| React.js                | Frontend development              |
| Vite                    | Development server and build tool |
| JavaScript              | Application logic                 |
| Tailwind CSS            | Responsive UI styling             |
| React Router DOM        | Navigation and routing            |
| Firebase Authentication | User authentication               |
| Cloud Firestore         | Database management               |
| Cloudinary              | Image upload and optimization     |
| Lucide React            | Icons                             |
| React Toastify          | Notifications                     |
| Git & GitHub            | Version control                   |
| Vercel                  | Application deployment            |

---

## 🏗️ System Architecture

FarmDirect follows a modern cloud-based architecture integrating frontend services, authentication, database management, and cloud image hosting.

```text
                  FARMER / CONSUMER
                          |
                          ▼
                   REACT FRONTEND
                 (Vite + Tailwind CSS)
                          |
               ┌──────────┴──────────┐
               ▼                     ▼
       FIREBASE AUTH          APPLICATION MODULES
       Authentication         Marketplace
       User Verification      Farmer Dashboard
       Role Management        Consumer Dashboard
                              Crop Management
                              Government Schemes
               |                     |
               └──────────┬──────────┘
                          ▼
                   CLOUD FIRESTORE
                       Database
                          ▲
                          |
                  CROP INFORMATION
                     IMAGE URLS
                          ▲
                          |
                      CLOUDINARY
                    Image Upload
                  Image Optimization
                          |
                          ▼
                         VERCEL
                    Website Hosting
```

### Architecture Components

- **React Frontend:** Provides the user interface and application functionality.
- **Firebase Authentication:** Handles user registration and authentication.
- **Cloud Firestore:** Stores user profiles, crop listings, and application data.
- **Cloudinary:** Manages crop and profile image uploads and optimization.
- **Vercel:** Hosts and deploys the production website.

---

## 🔄 Application Workflow

1. **User Registration:** Farmers and consumers register on the platform.
2. **Authentication:** Firebase Authentication verifies user credentials.
3. **Role Verification:** Users are redirected to their respective dashboards.
4. **Crop Management:** Farmers add crop details, including name, price, quantity, and location.
5. **Image Upload:** Crop images are uploaded to Cloudinary.
6. **Database Storage:** Crop information and generated image URLs are stored in Cloud Firestore.
7. **Marketplace:** Published crop listings become available to consumers.
8. **Consumer Interaction:** Consumers browse crops, search listings, and view crop details.
9. **Order Placement:** Consumers can place orders using Cash on Delivery.
10. **Government Schemes:** Users can explore agricultural schemes and access official resources.

---

## 📂 Repository Structure

The repository contains project documentation and the main website application.

```text
FarmDirect/
│
├── DOCUMENTATION/
│   └── Project documentation and resources
│
├── farmdirect-website/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── services/
│   │   ├── config/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   └── index.html
│
└── README.md
```

*Note: This structure is illustrative. Refer to the actual repository for the complete implementation.*

---

## ⚙️ Installation and Setup

Follow these steps to run FarmDirect locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Nandini-824/FarmDirect.git
```

### 2. Navigate to the Website Directory

```bash
cd FarmDirect/farmdirect-website
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `farmdirect-website` directory.

Configure the Firebase and Cloudinary environment variables using the exact variable names expected by your application.

**Important:** Never commit private API secrets or sensitive credentials to GitHub.

### 5. Start the Development Server

```bash
npm run dev
```

### 6. Open the Application

Visit the following URL in your browser:

```text
http://localhost:5173
```

---

## 🔐 Security

FarmDirect incorporates the following security considerations:

- Firebase Authentication for user identity management.
- Role-based access and protected application routes.
- Firestore Security Rules for database access control.
- Environment variables for application configuration.
- HTTPS-enabled production hosting through Vercel.

---

## 📸 Application Screenshots

The following screenshots can be added to showcase the application's user interface and functionality.

| Application Page   | Description                            |
| :----------------- | :------------------------------------- |
| Landing Page       | Introduction to FarmDirect             |
| Farmer Dashboard   | Crop and profile management            |
| Consumer Dashboard | Consumer-specific interface            |
| Marketplace        | Browse available agricultural products |
| Crop Details       | View crop and farmer information       |
| Government Schemes | Explore agricultural schemes           |

---

## 🚀 Future Enhancements

- Online payment gateway integration.
- AI-powered crop recommendations.
- Machine learning-based crop price prediction.
- Real-time farmer-consumer chat.
- Weather forecast integration.
- Live order and delivery tracking.
- Multilingual support.
- Automated government scheme updates.
- Live MSP and market price integration.

---

## 🎓 Internship Project

FarmDirect was developed as a collaborative team project under the **IEEE TechForGood 2026 Project-Based Summer Internship**.

The project focuses on applying modern web technologies to address real-world agricultural challenges and promote digital accessibility for farmers and consumers.

---

## 👩‍💻 Developed By

**Nandini Kumari & Ankita Jadhav**
**Mentor:** Sneha Kishor Deshmukh

---

## 🤝 Contributions

Suggestions, feedback, and contributions are welcome.

If you would like to contribute:

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Submit a pull request.

---
\<p align="center">

### 🌾 FarmDirect

**Empowering Farmers. Connecting Consumers.**

[🌐 Visit Live Website](https://farmdirectv1.vercel.app/)

\</p>
