# Media Search Engine (Redux Toolkit)

A modern, high-performance media search application built with **React**, **Vite**, and **Redux Toolkit**. It allows users to search across three different media types—**Photos**, **Videos**, and **GIFs**—using multiple API providers (Unsplash, Pexels, and GIPHY).

## 🚀 Features

- **Multi-Media Search:** Toggle between Photos, Videos, and GIFs using intuitive category tabs.
- **Global State Management:** Powered by Redux Toolkit for seamless data handling across components.
- **Personal Collection:** Save your favorite media items to a collection, persisted via `localStorage`.
- **Responsive UI:** Styled with **Tailwind CSS 4** for a clean, modern, and mobile-friendly design.
- **Real-time Notifications:** Integrated **React-Toastify** for visual feedback when adding or removing items.
- **API Integration:** Dynamic data fetching using **Axios** with error handling and loading states.

## 🛠️ Tech Stack

- **React 19**
- **Vite** (Build Tool)
- **Redux Toolkit** (State Management)
- **React Router 7** (Navigation)
- **Axios** (API Requests)
- **Tailwind CSS 4** (Styling)

## 🏃‍♂️ How to Run

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/redux-media-search.git
    cd redux-media-search
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Setup Environment Variables:**
    Create a `.env` file in the root directory and add your API keys:
    ```env
    VITE_UNSPLASH_KEY=your_unsplash_access_key
    VITE_PEXELS_KEY=your_pexels_api_key
    VITE_GIPHY_KEY=your_giphy_api_key
    ```

4.  **Run the development server:**
    ```bash
    npm run dev
    ```

5.  **Open in browser:**
    Visit `http://localhost:5173` to see the app in action!

## 📂 Project Structure

- `src/api/`: API fetching logic.
- `src/redux/`: Redux store and slices (`searchSlice`, `collectionSlice`).
- `src/components/`: Modular UI components like `SearchBar`, `ResultGrid`, and `Tabs`.
- `src/pages/`: Main application views (**Home** and **Collection**).
