# Nimbus Compute Website

A modern, responsive website for Nimbus Compute - offering pragmatic DevOps training and B2B services specializing in Azure, Terraform, GitHub Actions, and AKS.

## Overview

This is a static website showcasing Nimbus Compute's services including:
- **B2B Services**: Infrastructure as Code bootstraps, CI/CD acceleration, and cloud cost optimization
- **DevOps Course**: 10-12 week cohort-based training program
- **1:1 Mentorship**: Career guidance and project coaching

## Features

- 📱 **Responsive Design**: Mobile-first approach with hamburger navigation
- ⚡ **Fast Loading**: Pure HTML, CSS, and vanilla JavaScript
- 🎨 **Modern UI**: Clean design with gradients and smooth animations
- ♿ **Accessible**: ARIA labels and semantic HTML
- 📧 **Contact Form**: Interactive form with validation
- 🔗 **Smooth Scrolling**: Anchor navigation with offset for fixed header

## Project Structure

```
nimbus-site/
├── index.html          # Main HTML file
├── styles.css          # All CSS styles
├── app.js             # JavaScript functionality
├── assets/
│   └── logo.svg       # Nimbus Compute logo
├── Dockerfile         # Docker configuration for deployment
├── nginx.conf         # Nginx configuration
└── README.md          # This file
```

## Local Development

### Prerequisites

- Python 3.x (for local server)
- Or any static file server
- Modern web browser

### Quick Start

1. **Clone or navigate to the project directory**
   ```bash
   cd nimbus-site
   ```

2. **Start local server**
   ```bash
   # Using Python 3
   python -m http.server 8000
   
   # Or using Python 2
   python -m SimpleHTTPServer 8000
   
   # Or using Node.js (if you have it installed)
   npx serve . -p 8000
   ```

3. **Open your browser**
   Navigate to `http://localhost:8000`

### Alternative Servers

- **PHP**: `php -S localhost:8000`
- **Ruby**: `ruby -run -e httpd . -p 8000`
- **Live Server** (VS Code extension): Right-click `index.html` → "Open with Live Server"

## Docker Deployment

The project includes Docker configuration for containerized deployment:

1. **Build the Docker image**
   ```bash
   docker build -t nimbus-website .
   ```

2. **Run the container**
   ```bash
   docker run -p 80:80 nimbus-website
   ```

3. **Access the site**
   Navigate to `http://localhost`

## Deployment Options

### Static Hosting Services
- **Netlify**: Drag and drop the `nimbus-site` folder
- **Vercel**: Connect your Git repository
- **GitHub Pages**: Push to a repository and enable Pages
- **Azure Static Web Apps**: Deploy directly from GitHub

### Traditional Web Hosting
- Upload all files to your web server's public directory
- Ensure `index.html` is in the root directory

### CDN Deployment
- Upload files to any CDN service
- Configure appropriate MIME types for `.svg` files

## Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ⚠️ IE11 (basic functionality, some CSS features may not work)

## Technical Details

### CSS Features
- CSS Grid and Flexbox for layout
- CSS Custom Properties (variables)
- Modern animations and transitions
- Mobile-first responsive design

### JavaScript Features
- Vanilla JavaScript (no dependencies)
- Mobile menu toggle
- Smooth scrolling navigation
- Form validation and submission
- Dynamic year in footer

### Performance
- No external dependencies
- Optimized CSS with minimal unused code
- Compressed SVG logo
- Efficient JavaScript with event delegation

## Customization

### Colors
Main colors are defined as CSS custom properties in `styles.css`:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #1e40af;
    --accent-color: #3b82f6;
    /* ... */
}
```

### Content
- Edit `index.html` to modify text content
- Update sections, services, or course information
- Replace logo in `assets/logo.svg`

### Styling
- Modify `styles.css` for design changes
- The CSS is organized by sections for easy navigation
- Responsive breakpoints are clearly defined

## Contact Form

The contact form currently shows a success alert. To make it functional:

1. **Add backend processing** (PHP, Node.js, etc.)
2. **Use a service** like Formspree, Netlify Forms, or EmailJS
3. **Integrate with APIs** for email sending

Example with Formspree:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test across different browsers
5. Submit a pull request

## License

This project is proprietary to Nimbus Compute. All rights reserved.

## Support

For questions about the website or services, please contact Nimbus Compute through the contact form or visit the website at the deployed URL.

---

**Built with ❤️ for pragmatic DevOps education and training**



# Docker for Containerization.

## Build the Nimbus static site image

From the `nimbus-site` project directory, run:

```bash
docker build -t nimbus-site:v1 .
```

The `-t` option names the image `nimbus-site` and assigns it the tag `v1`. The final `.` tells Docker to use the current directory as the build context, where it can find the `Dockerfile` and the website files.

The build completed successfully. Docker used the `nginx:alpine` base image, removed Nginx’s default web content, copied the site files and Nginx configuration into the image, and exported the result as `nimbus-site:v1`. The `CACHED` message indicates Docker reused a previously built layer.

![Terminal output showing the successful Docker build of the Nimbus static site image, tagged nimbus-site:v1](image/docker-build-nimbus-site.png)

*Figure 1. Docker build output confirming that the Nimbus static site image was created and tagged as `nimbus-site:v1`.*

 ## Verify the image in Docker Desktop

After the build finishes, open Images in Docker Desktop and select the Local tab. The image list shows nimbus-site with the v1 tag, confirming that the image is available locally. In this screenshot, its image ID begins with b5b2b3b150f4, and its displayed size is 93.7 MB.

![The Image below shows docker image build in a docker desktop](image/image-docker-desktop.png)


# Run your container
`docker run --rm -p 8080:80 nimbus-site:v1`

Run and verify the Nimbus site

Start a container from the image:

`docker run --rm -p 8080:80 nimbus-site:v1`

Note:
When you run the command above, the `DockerDesktop` is going to add a container name by default.
but you can do that adding a container name manually to suit your choice.
eg `docker run --name nimbus-site-container -d -p 8080:80 nimbus-site:v1`

![The Image shows docker run with container](image/docker-run-with-container.png)

Another result after including a container name on the command line.

![The Image shows the container name in the docker desktop](image/docker-container-docker-desktop.png)


The docker run command starts a container using the `nimbus-site:v1` image. The `-p 8080:80` option forwards requests from `port 8080` on the computer to `port 80` in the container, where Nginx listens. The `--rm` option removes the container after it stops; the image remains available.

While the command is running, open `http://localhost:8080` in a browser. The terminal stays attached to the container and displays Nginx startup messages and request logs. In this example, Nginx returns 200 for the page and its CSS, logo, and JavaScript files, confirming that it served them successfully.

![The Image shows the command for displaying the container and the Image](image/docker-run.png)

Below is the successful display of the static site via `localhost`

![The Image shows the display of the site](image/localhost-nimbus-site.png)


# The next phase is to deploy the build app on the acr resource in azure.

At this point If you want to plug in your terraform with azure, you have to run az login the followed by a number, the proceed.

### Authenticate to Azure before provisioning ACR

Before Terraform can manage Azure resources, sign in with the Azure CLI from the project environment:

```bash
az login
```

After authentication, the CLI displays the available tenants and subscriptions. Enter the number for the subscription you want to use, then press **Enter**. In the screenshot, option `1` is selected, and the CLI confirms the active tenant and subscription.

Check the active subscription with:

```bash
az account show --output table
```

If you need to switch subscriptions, run:

```bash
az account set --subscription "<SUBSCRIPTION_NAME_OR_ID>"
```

This signs the Azure CLI in; it does not create the registry or upload the image. Terraform can use the Azure CLI session when its Azure provider is configured for CLI authentication. Azure Container Registry (ACR) stores container images. After Terraform provisions the registry, push the `nimbus-site:v1` image to it; a separate service is needed to run the application.

![Azure CLI output showing sign-in and selection of the active tenant and subscription](image/az-login.png)

*Figure 4. Azure CLI sign-in output showing the available subscription and the selected active subscription.*

![Here shows the Image of the az login](image/az-login.png)

The next is to deploy the infrastructure on the azure using terraform.
below is the terraform output showing the `acr name:nimbusrgacrg6cr4`

![The output image showing the acr infrastructure](image/acr-resources-created.png)

Below is the error is Image I got when trying to login my acr resources on azure.

![The error on acr login](image/acr-login-error.png)

Below are the steps on how I resolved it.

![The Image shows the steps trying to resolve the acr log](image/resolving-error.png)

# Resolving the error

- The `ACR` was created. 
- Azure sign-in works. 
- The curl result confirms the registry can be reached. 
- The `401` is normal for a request without login credentials. Microsoft’s ACR guidance

The remaining problem is Docker Desktop’s connection during az acr login. First, fully restart Docker Desktop, then try:

At this point I have to restart my docker desktop and tried again, behold, the error resolved.

![The Image shows the ACR login](image/acr-login.png)

After the login succeeded, I have to tag the Image and push to the `ACR` 

below is the tagging of the image and the error on pushing to the `acr`

![The Image shows the tagging and pushing error](image/tagging-and-pushing-error.png)


At this point I have to go back on the `Docker Desktop → Settings → Resources → Proxies`. If you don’t use a proxy, choose No proxy. If you do use one, check that its HTTPS setting is correct, then, restart the docker desktop and push again.

![The Image shows the tagging and pushing error](image/error-on-push.png)


# Finally, Image was successfully pushed to the ACR.

![Image shows the docker image finally pushed](image/docker-image-pushed.png)

Finally I have to logging my azure the check the image on the `acr`

Image below shows the steps to check it out.

![The Image shows the image pushed on the acr in azure](image/resource-group1.png)

![The Image shows the image pushed on the acr in azure](image/resource-group2.png)

![The Image shows the image pushed on the acr in azure](image/resource-group3.png)