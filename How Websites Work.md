# TryHackMe: How Websites Work

**Platform:** TryHackMe  
**Room:** How Websites Work  
**Difficulty:** Beginner  
**Status:** Completed

## Overview

I learned how websites work and how their front-end and back-end components interact. The room introduced HTML and JavaScript, then covered sensitive data exposure and HTML injection through beginner-friendly practical exercises.

## 1. How Websites Work

When I visit a website, my browser sends a request to a web server. The server responds with data that the browser uses to display the page.

A website has two main components:

- **Front end:** The part of the website rendered in the browser.
- **Back end:** The server-side component that processes requests and returns responses.

**Answer**

- What term describes the component of a web application rendered by your browser? **`Front End`**

## 2. HTML

I learned that HTML defines the structure and content of a webpage. HTML elements, also called tags, tell the browser how to display content. Elements can include attributes such as `class`, `id`, and `src`.

In the practical exercises, I fixed a broken cat image and added a dog image to the page.

<img width="1920" height="961" alt="1" src="https://github.com/user-attachments/assets/86296e6f-aefc-4abc-9cfd-58b22922901e" />

<img width="1920" height="950" alt="2" src="https://github.com/user-attachments/assets/21f662d6-3371-4104-901e-ba52e1e8b6c6" />

**Answers**

- Hidden text revealed by fixing the broken image: **`HTMLHERO`**
- Text in the dog image: **`DOGHTML`**

## 3. JavaScript

I learned that JavaScript makes webpages interactive. It can change page content, respond to events such as clicks, and update elements dynamically.

In the practical exercises, I changed the content of the demo element and added a button that updated its text when clicked.

<img width="1920" height="926" alt="3" src="https://github.com/user-attachments/assets/c77844b3-3064-4dd4-acb9-f1998f982d56" />

<img width="961" height="349" alt="4" src="https://github.com/user-attachments/assets/83a00e95-d3e4-4240-add2-11b868615c36" />

**Answer**

- Flag: **`JSISFUN`**

## 4. Sensitive Data Exposure

I learned that sensitive data exposure can occur when a website fails to protect information in its front-end source code. Reviewing a page’s source can reveal information that developers meant to remove, such as credentials or hidden links.

<img width="1920" height="959" alt="5" src="https://github.com/user-attachments/assets/470c1500-e8ae-4e84-acac-1d4d43e00e7d" />

**Answer**

- Password hidden in the website’s source code: **`testpasswd`**

## 5. HTML Injection

I learned that HTML injection can occur when a website displays user input without properly sanitizing it. If submitted input is treated as HTML instead of plain text, it can affect how the page is displayed.

The exercise involved injecting HTML so that a link to the specified website appeared on the page.

<img width="1918" height="966" alt="7" src="https://github.com/user-attachments/assets/5d19f62d-6f28-4ed9-a1e0-8056b91ee01a" />

**Answer**

- Flag: **`HTML_INJ3CTI0N`**

## 6. Key Takeaways

- Websites have front-end and back-end components.
- HTML defines the structure and content of webpages.
- JavaScript adds interactivity to webpages.
- Sensitive information can sometimes be exposed in page source code.
- Websites should sanitize user input before displaying it to help prevent HTML injection.

## 7. Conclusion

Overall, this room helped me understand the basics of how websites are built and how the browser interacts with a web server. The practical exercises introduced HTML, JavaScript, source-code review, and the importance of handling user input safely.

**Room status:** Completed
