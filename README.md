# Task 5: Host a Static Website with GitHub Pages

## Project Overview
Created and deployed a responsive static portfolio website using HTML and CSS with GitHub Pages.

## Technologies Used
- HTML5
- CSS3
- Git
- GitHub
- GitHub Pages

## Project Structure
```text
T5-GitHub-Pages/
├── index.html
├── style.css
└── README.md
```

## Project Implementation Steps

### Step 1: Create Project
Created a project folder and HTML and CSS files using VS Code.

### Step 2: Develop Website
- Created the portfolio website using `index.html`.
- Customized the design using `style.css`.
- Added About, Skills, Projects, and Contact sections.

### Step 3: Initialize Git
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
```

### Step 4: Connect GitHub Repository
```bash
git remote add origin https://github.com/saiseeram23/T5-GitHub-Pages.git
git push -u origin main
```

### Step 5: Deploy Website
1. Open GitHub repository.
2. Go to Settings → Pages.
3. Select Source: Deploy from a branch.
4. Select Branch: `main`.
5. Select Folder: `/ (root)`.
6. Click Save.

### Step 6: Update Website
```bash
git add .
git commit -m "Update website"
git push
```

## Project Links

**GitHub Repository:**  
https://github.com/saiseeram23/T5-GitHub-Pages

**Live Website:**  
https://saiseeram23.github.io/T5-GitHub-Pages/

## Interview Questions and Answers

### 1. What is GitHub Pages?
GitHub Pages is a free hosting service provided by GitHub to deploy static websites directly from a repository.

### 2. Can you host dynamic applications on GitHub Pages?
No. GitHub Pages supports static content such as HTML, CSS, and JavaScript. It does not run backend applications or server-side code.

### 3. What are the limitations of GitHub Pages?
- Supports static websites only.
- No server-side processing.
- No backend database hosting.
- Has usage and build limits.

### 4. How do you update a website hosted on GitHub Pages?
I update the files locally, commit the changes, and push them to GitHub. GitHub Pages automatically redeploys the website.

### 5. What happens when you delete the repository?
The website hosted through that repository will no longer be available.

### 6. What is the default file that loads?
`index.html` is the default entry point for the website.

### 7. Can you use a custom domain with GitHub Pages?
Yes. GitHub Pages supports custom domains by configuring DNS records and adding the domain in repository settings.

## Outcome
Successfully deployed a static portfolio website using GitHub Pages and learned basic website hosting, Git version control, and deployment.