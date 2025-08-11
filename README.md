# Jenkins Custom Assets & Deployment

![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-blue)  
![License](https://img.shields.io/badge/license-MIT-green)  
![Status](https://img.shields.io/badge/status-active-success)

This repository contains the **Jenkins WAR package** and **custom UI assets** for customizing and deploying Jenkins with your own branding and styles.

---

## 📑 Table of Contents
1. [Overview](#overview)  
2. [Repository Contents](#repository-contents)  
3. [Usage](#usage)  
4. [Custom UI Integration](#custom-ui-integration)  
5. [Logo Previews](#logo-previews)  
6. [Notes](#notes)  
7. [License](#license)  

---

## 📌 Overview
This project provides:
- **Jenkins WAR** file for deployment.  
- **Custom JavaScript & CSS** for UI modifications.  
- **Logos** to personalize the Jenkins interface.  
- A **readme.txt** with extra notes.  

It is intended for situations where you want to deploy Jenkins with your own style and branding.

---

## 📂 Repository Contents

| File                          | Description |
| ----------------------------- | ----------- |
| `jenkins.war`                 | Jenkins WAR package for deployment. |
| `index.js`                    | JavaScript file for custom UI logic. |
| `readme.txt`                  | Additional plain-text notes. |
| `sopra-logo-nobg.png`         | Logo image without background. |
| `sopra-logo.png`              | Logo image with background. |
| `style.css`                   | Custom CSS styles for Jenkins UI. |

---

## 🚀 Usage

### 1. Deploy Jenkins WAR
Run Jenkins locally using:
```bash
java -jar jenkins.war

By default, Jenkins will be accessible at:

http://localhost:8080

2. Apply Custom UI

    Copy the following files into Jenkins’ userContent directory:

index.js
style.css
sopra-logo-nobg.png
sopra-logo.png

Default path:

    /var/lib/jenkins/userContent/

    Restart Jenkins to load the new assets.

🎨 Custom UI Integration

You can inject these styles and scripts into Jenkins pages using:

    HTML Injection plugins like "Simple Theme Plugin".

    Custom Groovy scripts in Jenkins configuration.

Example configuration in Manage Jenkins → Configure System → Theme:

http://<your-jenkins>/userContent/style.css
http://<your-jenkins>/userContent/index.js

🖼 Logo Previews
Without Background	With Background
Logo No BG	Logo BG
📌 Notes

    Ensure plugins like Simple Theme Plugin are installed for full customization.

    Backup your Jenkins data before replacing the WAR file.

    Test changes in a non-production environment first.

📜 License (MIT)

MIT License

Copyright (c) 2025 javvher

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the “Software”), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

Author: javvher , mahdikacem
Repository: jenkins
