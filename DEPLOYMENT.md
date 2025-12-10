# How to Deploy and Run This Application

This project includes a Node.js backend and a React frontend, which means it cannot be hosted on a static site hosting service like GitHub Pages. It requires a server environment that can run Node.js.

Here are two common ways to run this application:

## Option 1: Deploying to a Hosting Service (Recommended)

The easiest way to get this application online is by using a platform-as-a-service (PaaS) like [Render](https://render.com/), which has a free tier and is already configured for this project.

The repository contains a `render.yaml` file, which tells Render everything it needs to know to deploy your application automatically.

### Steps to Deploy on Render:

1.  **Create a Render Account:**
    *   Go to [render.com](https://render.com) and sign up for a free account.

2.  **Connect Your GitHub Account:**
    *   In your Render dashboard, connect your GitHub account.

3.  **Create a New Web Service:**
    *   Click the "New +" button and select "Web Service".
    *   Choose this repository from the list of your GitHub repositories.

4.  **Deploy:**
    *   Render will automatically detect the `render.yaml` file and pre-fill the deployment settings.
    *   The command used to run the application is `npm install && npm run build && node server.js`.
    *   Click "Create Web Service" to start the deployment.

After a few minutes, Render will provide you with a public URL where you can access your live application.

## Option 2: Running Locally on Your Own Computer

If you want to run the application on your own machine for development or testing, follow these steps.

### Prerequisites:

*   **Node.js and npm:** You must have Node.js installed. You can download it from [nodejs.org](https://nodejs.org/). `npm` is included with the Node.js installation.
*   **Git:** You need Git to download the repository code.

### Steps to Run Locally:

1.  **Download the Code:**
    *   Open your terminal (Command Prompt, PowerShell, or Terminal on macOS/Linux).
    *   Run the following command to clone the repository:
        ```bash
        git clone https://github.com/DogeNetwork/dogeub.git
        ```

2.  **Navigate to the Project Directory:**
    *   ```bash
        cd dogeub
        ```

3.  **Install Dependencies:**
    *   Install all the required Node.js packages by running:
        ```bash
        npm install
        ```

4.  **Build the Frontend:**
    *   Compile the React application into static files:
        ```bash
        npm run build
        ```

5.  **Start the Server:**
    *   Run the Node.js server:
        ```bash
        node server.js
        ```
    *   You should see a confirmation message in your terminal, like `Server running on 2345`.

6.  **Access the Application:**
    *   Open your web browser and navigate to **http://localhost:2345**.

You should now see the application running locally. To stop the server, go back to your terminal and press `Ctrl + C`.
