# Create Post App

A social media post creation application built with React and Vite.

## 🚀 Live Demo
**[https://createpostsites.netlify.app](https://createpostsites.netlify.app)**

## 📋 Features
- **Create Posts**: Add new posts with title, body, user ID, reactions, and tags.
- **View Posts**: Browse a list of all posts.
- **Responsive Design**: Optimized for both desktop and mobile devices using Bootstrap.
- **SPA Navigation**: Smooth client-side routing.

## 🛠️ Tech Stack
- **Frontend**: React, Vite
- **Styling**: Bootstrap, CSS
- **State Management**: React Context API (`useReducer`)
- **Deployment**: Netlify

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/shreyashagrawal00/CreatePost.git
   cd CreatePost
   ```

2. **Navigate to the project directory**
   ```bash
   cd 09media
   ```

3. **Install dependencies**
   ```bash
   npm install
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Build for production**
   ```bash
   npm run build
   ```

## 📂 Project Structure
The project source code is located in the `09media` directory.

- `src/components`: Reusable UI components (Sidebar, Header, CreatePost, etc.)
- `src/store`: Context API store for managing post data.
- `public/_redirects`: Netlify configuration for SPA routing.
