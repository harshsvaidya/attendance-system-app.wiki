Face Attendance System App
Welcome to the Face Attendance System App! This Python-based application leverages InsightFace for facial recognition and Streamlit for its user-friendly interface. Developed by Harsh Vaidya, this project provides a seamless way to manage attendance using advanced facial recognition technology.

We invite open-source contributors to enhance this project further! 🚀

Table of Contents
[About the Project](https://github.com/harsh432004/attendance-system-app/wiki/Home/_edit#about-the-project)
[Features](https://github.com/harsh432004/attendance-system-app/wiki/Home/_edit#features)
[Getting Started](https://github.com/harsh432004/attendance-system-app/wiki/Home/_edit#getting-started)
[Project Setup for Contributors](https://github.com/harsh432004/attendance-system-app/wiki/Home/_edit#project-setup-for-contributors)
[Contributing](https://github.com/harsh432004/attendance-system-app/wiki/Home/_edit#contributing)
[License](https://github.com/harsh432004/attendance-system-app/wiki/Home/_edit#license)
[Contributors](https://github.com/harsh432004/attendance-system-app/wiki/Home/_edit#contributors)
[Support](https://github.com/harsh432004/attendance-system-app/wiki/Home/_edit#support)
About the Project
The Face Attendance System App is designed to simplify attendance management by leveraging facial recognition. This project is perfect for use in classrooms, offices, or any setting where attendance tracking is required.

Features
Real-Time Facial Recognition: Utilizes the powerful InsightFace library for accurate and efficient facial recognition.
Streamlit Interface: A simple, interactive, and user-friendly web-based interface.
Redis Integration: Enables fast data storage and retrieval for real-time performance.
Open Source: Contributions are welcome from developers worldwide!
Getting Started
To quickly set up and run the application on your local machine:

Clone the Repository

sh
Copy code
git clone https://github.com/harsh432004/attendance-system-app
Navigate to the Project Directory

sh
Copy code
cd attendance-system-app
Install Dependencies

sh
Copy code
pip install -r requirements.txt
Run the Application

sh
Copy code
streamlit run app.py
Access the App
Open your browser and visit http://localhost:8501/ to access the app.

Project Setup for Contributors
Setting Up the Development Environment
Follow these steps to set up the project for development and contributions:

Set Up a Virtual Environment

sh
Copy code
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
Install Required Libraries
Install dependencies inside and outside the virtual environment:

sh
Copy code
pip install -r requirements.txt
pip install insightface
Download Required Models

Download the buffalo_l and buffalo_sc models from the official [InsightFace repository](https://github.com/deepinsight/insightface/tree/master/python-package).
Place the downloaded models in the appropriate directory within the project.
Set Up Redis

Install and set up a Redis instance.
You can use [Redis Cloud](https://cloud.redis.io/) or install Redis locally on your machine.
Run the Application for Development
Test your setup by running:

sh
Copy code
streamlit run app.py
Contributing
We welcome contributions from the open-source community! Here's how you can contribute:

Fork the Repository
Click the "Fork" button at the top-right corner of this page.

Create a Branch
Create a new branch for your feature or bug fix:

sh
Copy code
git checkout -b feature-name
Make Changes
Add your changes to the codebase and test them thoroughly.

Commit Your Changes
Commit your changes with a meaningful message:

sh
Copy code
git commit -m "Description of changes"
Push Your Changes
Push your changes to your forked repository:

sh
Copy code
git push origin feature-name
Create a Pull Request
Submit a pull request to the original repository. Include a clear description of your changes, screenshots (if applicable), and the motivation behind them.

Contribution Guidelines
Ensure your code adheres to the project's coding standards.
Test your changes locally before submitting a pull request.
Include comments and documentation for new features.
License
This project is licensed under the MIT License. See the [LICENSE](https://github.com/harsh432004/attendance-system-app/wiki/Home/LICENSE) file for details.

Contributors
Harsh Vaidya - Lead Developer
Want to see your name here? [Contribute to the project!](https://github.com/harsh432004/attendance-system-app/wiki/Home/_edit#contributing)

Support
For any inquiries, issues, or support, feel free to reach out:

Harsh Vaidya
📧 Email: harshvaidya432004@gmail.com