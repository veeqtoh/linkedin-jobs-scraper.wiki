# **LinkedIn Job Scraper Flask App Wiki**

Welcome to the official wiki for the LinkedIn Job Scraper Flask App! This repository hosts a powerful web application that streamlines the process of scraping job listings from LinkedIn using the Flask framework, Beautiful Soup, and requests libraries. This wiki is here to provide you with comprehensive documentation on how to use, contribute, and understand the project.

## **Table of Contents**
1. [Getting Started](https://chat.openai.com/c/3b4400d6-cdf0-4f6e-8c48-3d6654d1e1c0#getting-started)
2. [Features](https://chat.openai.com/c/3b4400d6-cdf0-4f6e-8c48-3d6654d1e1c0#features)
3. [Usage](https://chat.openai.com/c/3b4400d6-cdf0-4f6e-8c48-3d6654d1e1c0#usage)
4. [Configuration](https://chat.openai.com/c/3b4400d6-cdf0-4f6e-8c48-3d6654d1e1c0#configuration)
5. [Contributing](https://chat.openai.com/c/3b4400d6-cdf0-4f6e-8c48-3d6654d1e1c0#contributing)
6. [Code of Conduct](https://chat.openai.com/c/3b4400d6-cdf0-4f6e-8c48-3d6654d1e1c0#code-of-conduct)
7. [Issues and Bugs](https://chat.openai.com/c/3b4400d6-cdf0-4f6e-8c48-3d6654d1e1c0#issues-and-bugs)
8. [Contact](https://chat.openai.com/c/3b4400d6-cdf0-4f6e-8c48-3d6654d1e1c0#contact)
9. [License](https://chat.openai.com/c/3b4400d6-cdf0-4f6e-8c48-3d6654d1e1c0#license)

## **Getting Started**
To start using the LinkedIn Job Scraper Flask App, follow these steps:
1. Clone the repository:

`git clone https://github.com/veeqtoh/linkedin-jobs-scraper.git`

2. Install the required dependencies:

`pip install -r requirements.txt`

3. Run the Flask app:

`python app.py`

4. Open your web browser and navigate to http://127.0.0.1:5000/ to access the app.

## **Features**
The LinkedIn Job Scraper Flask App offers the following features:

* Scrapes job listings from LinkedIn job search pages for multiple countries.
* Extracts job details such as title, company, description, criteria, and location.
* Provides data in CSV format for easy analysis and storage.
* Handles pagination to scrape multiple pages of job listings.

## **Usage**
Currently, visiting the main page (http://127.0.0.1:5000/) triggers the scraping process, and you can monitor the progress in the terminal.

### **Configuration**
You can customize the job search URLs by modifying the 'links' dictionary in 'app.py'. This allows you to target specific countries, work types, and search preferences.

## **Contributing**
We welcome contributions to the LinkedIn Job Scraper Flask App! Whether you're reporting a bug, suggesting new features, or making improvements, your input is valuable to the community. To contribute:

* Fork the repository to your GitHub account.
* Clone the forked repository to your local machine.
* Create a new branch for your changes.
* Make your changes, test the app, and maintain coding standards.
* Commit your changes and push to your forked repository.
* Create a pull request to the original repository, describing your changes.

## **Code of Conduct**
Please adhere to the project's Code of Conduct when participating in any way. Be respectful and considerate of others' contributions and viewpoints.

## **Issues and Bugs**
If you encounter issues, have questions, or want to discuss improvements, feel free to create an issue. Provide as much detail as possible for a helpful response.

## **Contact**
If you need assistance or have questions, you can contact the project maintainers via email or social media @veeqtoh.

## **License**
This project is licensed under the MIT License, which means you are free to use, modify, and distribute the code as long as you follow the terms of the license.

**Note**: This app is designed for exploratory and research purposes only. Always adhere to LinkedIn's terms of use and respect website policies when scraping. Web scraping can be fragile and may break if the website's structure changes.





