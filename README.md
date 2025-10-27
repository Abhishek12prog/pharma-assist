# 💊 Pharmacy Assistant - AI-Powered Medicine Finder

![Pharmacy Assistant](https://img.shields.io/badge/Pharmacy-Assistant-brightgreen)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Flask](https://img.shields.io/badge/Flask-2.3%2B-lightgrey)
![AI](https://img.shields.io/badge/AI-Powered-orange)

A comprehensive, real-time pharmacy management system that helps users find medicines across multiple pharmacies with AI-powered assistance and intelligent medicine recommendations.

## 🚀 Features

### 🔐 Authentication System
- **Dual Login System**: Separate interfaces for customers and pharmacy owners
- **Secure Authentication**: Password hashing and session management
- **Role-based Access Control**: Different functionalities based on user type

### 💊 Medicine Search & Discovery
- **Real-time Search**: Find medicines by name or brand across all pharmacies
- **Stock Availability**: Live stock information with quantities and prices
- **Location-based Results**: Pharmacies sorted by distance from user
- **Interactive Maps**: Visual representation of pharmacy locations

### 🏪 Pharmacy Owner Dashboard
- **Inventory Management**: Add, update, and delete medicine stocks
- **Image Upload**: Add medicine pictures with secure file handling
- **Price Management**: Set and update medicine pricing
- **Multi-pharmacy Support**: Manage multiple pharmacy locations

### 🤖 AI-Powered Assistance
- **Free AI Chatbot**: Medicine information and health guidance
- **Smart Recommendations**: ML-based similar medicine suggestions
- **Rule-based Fallback**: Reliable responses when AI is unavailable
- **Medicine Substitution**: Intelligent alternatives when medicine is out of stock

### 🗺️ Location Services
- **Interactive Maps**: Folium-based pharmacy locator
- **Distance Calculation**: Geopy-powered distance measurements
- **Real-time Positioning**: User location detection

## 🛠️ Technology Stack

### Backend
- **Python 3.8+**
- **Flask** - Web framework
- **SQLAlchemy** - ORM
- **Flask-Login** - Authentication
- **Werkzeug** - Security

### AI & Machine Learning
- **Transformers** - Hugging Face AI models
- **Sentence Transformers** - Similarity detection
- **Scikit-learn** - ML algorithms
- **Cosine Similarity** - Medicine recommendations

### Frontend
- **HTML5/CSS3** - Structure and styling
- **Bootstrap 5** - Responsive design
- **JavaScript** - Interactive features
- **Folium** - Interactive maps

### Database
- **SQLite** - Development database
- **SQLAlchemy Migrations** - Database management

## 📋 Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Modern web browser
- 500MB free disk space

## ⚡ Quick Installation

### 1. Clone or Download the Project
```bash
# Create project directory
mkdir pharmacy-assistant
cd pharmacy-assistant
