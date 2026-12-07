
# AWS Architecture – Personal Portfolio Website

## 1. Architecture Overview

This project uses Amazon S3 to host a static
personal portfolio website.

The website files are stored as objects inside
an Amazon S3 bucket.

Visitors access the website through the S3
static website endpoint.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A[Website Visitor]
    B[Internet]
    C[Amazon S3 Static Website Endpoint]
    D[S3 Bucket]

    E[index.html]
    F[style.css]
    G[script.js]
    H[assets/profile.jpg]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    D --> G
    D --> H
```

## 3. AWS Components

### Amazon S3

Stores the website files and provides
static website hosting.

### S3 Bucket

Contains the HTML, CSS, JavaScript,
and profile image files.

### Static Website Endpoint

Allows visitors to access the hosted website.

## 4. Website Request Flow

1. Visitor opens the portfolio website URL.
2. Request reaches the S3 website endpoint.
3. Amazon S3 retrieves the requested website object.
4. Browser loads HTML, CSS, JavaScript and images.
5. Portfolio website is displayed to the visitor.

## 5. Architecture Benefits

- Simple deployment process.
- No server management required.
- Suitable for static websites.
- Low infrastructure complexity.
- Easy integration with GitHub.
