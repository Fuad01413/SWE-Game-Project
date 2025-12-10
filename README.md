🎮 Doodle Game (SFML)

A simple yet fun Doodle Jump–style platformer game built using C++ and SFML.
The player controls a character that jumps upward by landing on platforms while avoiding falling out of the screen.

🚀 Features

🟦 Smooth 2D graphics using SFML

➡️ Left/Right movement

🟩 Random platform generation

🪂 Gravity + jumping physics

🎯 Simple, fast gameplay loop

⛔ Game automatically closes when player falls

📂 Project Structure

/your-project-folder

│── images/

     ├── background.png

     ├── platform.png

     └── doodle.png

│── main.cpp

│── README.md


🛠️ Requirements

Make sure you have:

C++ Compiler (GCC, Clang, MSVC)

SFML 2.5+ installed

Graphics

Window

System

🎮 Controls

Key	Action

←	Move Left

→	Move Right

🧠 Game Logic Overview

Platforms are randomly generated at start

Player falls due to gravity (dy += 0.2)

When landing on a platform, velocity reverses (dy = -10)

Camera effect: platforms move downward when player reaches a threshold

Game ends when the player falls off the bottom of the screen

🎥 Gameplay Video


https://github.com/user-attachments/assets/af363f7c-b131-4f9f-af6c-de14e6a40f39

📦 Future Improvements (Optional Ideas)

Add score system

Add sound effects

Add enemies or moving platforms

Add menu UI

Add animations
