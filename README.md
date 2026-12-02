# Creating a Digital Portfolio Part 2 – GitHub Option
Welcome! In this workshop, you will be using **GitHub Pages** to deploy your website to the internet. 

## Overview
- [1. Fork the repository](#1-fork-the-repository)
- [2. Design the home page](#2-design-the-home-page)
- [3. Push your code](#3-push-your-code)
- [4. Deploy!](#4-deploy-your-website)

## 1. Fork the Repository
The first step is to fork this repository. Forking allows you to copy someone else's repository onto your machine and make your own changes to it without affecting the original. 
- Click the `Fork` button at the top right and press `Create a new fork`

<p align="center">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/b7714987-964c-4615-bd62-4639b5b01154" />
</p>

- Name your repo to your-username.github.io so your site lives at the root url and press green `Create fork` button
- For example, because my username is kylelin23, I would name it to kylelin23.github.io

## 2. Design the Home Page
### Set Up
- Open Visual Studio Code
- Press `Clone Git Repository...` and `Clone from GitHub`
- Select your digital portfolio repository (the name should be your-username.github.io)
- Choose where to save your repository and select `Select as Repository Destination`
- Press `Open` when prompted to open the repository
- To view the website, right click `index.html` and press `Open with Live Server`
<p align= "center">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/dd899172-5357-4952-b1a7-0671c9e7dde1" />
</p>
You can then view your website in your browser, and every time you update your code, your website will automatically refresh!

### Add HTML Elements
HTML elements are the building blocks of the webpage. Each one is a piece of content on the page. 
They consist of an opening tag, the content, and the closing tag. The tags describe what type of element is being displayed, while the content is what is inside the element. 
- Add a heading element

`<h3>Heading Name</h3>`

In this example, the opening tag is `<h3>`, the content is `Heading Name`, and the closing tag is `</h3>`. 

- Add a paragraph element

`<p>Here is a little bit about me! </p>`

- Add an image element (Note: image tags are special because they are self-closing)

`<img src = "images/cal-poly-logo.png" width = "100"/>`

- src and width are attributes, meaning that they give extra information about the element. src provides the file path to the image, while width provides the width of the image in pixels. I have added an image in the `images` folder for you to add to your website. 

### Add CSS Styling
CSS adds style to your elements. 
- Format

```
css selector {
  property: value;
}
```

The CSS Selector describes where the styles are applied, while the property and value describe how the styles are applied. 

- Color
Adding color to all of the h1 elements.
```
h1 {
  color: darkgreen;
}
```

## 3. Push Your Code
- Go to the `Source Control` Panel (third icon on the left)
<p align = "center">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/b0914aac-c344-4a67-9ba2-cce8d48a1109" />
</p>

- Stage your files by pressing the `+` button next to the file
<p align = "center">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/a4e84196-80a6-4cff-9747-0a01339b391c" />
</p>

- Enter in a commit message in the text box describing your changes. Make it short and to the point, like "added project description"
<p align = "center">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/3a408fbc-fbfc-4079-82fc-51a96e29720f" />
</p>

- Push your code to the GitHub repository
<p align = "center">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/f718092a-0d3d-45d3-bfe6-220e9af7797d" />
</p>

## 4. Deploy Your Website
- Go to `Settings`

<p align = "center">
  <img width="800" alt="image" src="https://github.com/user-attachments/assets/172250ea-3f05-4761-823c-750f1785d748" />
</p>

- Go to the `Pages` section

<p align="center">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/45aa03ff-57da-46dd-85c3-a3f6ac48d5ae" />
</p>

- Choose the `main` branch and press `Save`

<p align = "center">
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/e7739f63-64e1-4ba0-a956-cefdecd7c0c9" />
</p>

- After a couple of minutes, you can see your website at `https://your-username.github.io`! 

Note: In the future, all you need to do is push to the repository and it will automatically deploy. 
