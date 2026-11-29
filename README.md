# 🔬 Study Misconception Solver

### Predict it. Watch it. Unlearn it.

I created **Study Misconception Solver** as an interactive physics learning experience to address some of the common misconceptions students develop while studying fundamental concepts in mechanics. As someone with a background in Physics and an interest in science communication and educational technology, I believe that understanding a scientific concept becomes much easier when we can actually visualise what is happening rather than simply memorising a formula or reading an explanation.

The idea behind this project is quite simple: instead of immediately revealing the correct answer, I wanted to let users make their own predictions first, observe an interactive simulation, and then understand why their initial assumptions might have been incorrect. In other words, the objective is not just to test someone's knowledge but also to help them recognise and correct misconceptions through visual learning.

## ⚡ What does this project cover?

The current version contains three interactive physics challenges, each addressing a commonly misunderstood concept in classical mechanics.

**1. Free Fall – Does a heavier object fall faster?**

We often assume that a heavier object must fall faster than a lighter one because it has greater mass. In this experiment, users are asked to predict which of two objects will reach the ground first when dropped simultaneously.

Once the answer is locked in, an animation demonstrates both objects falling and reaching the ground at the same time. The simulation assumes ideal free-fall conditions, meaning air resistance is neglected.

The underlying concept is that gravitational acceleration near Earth's surface is approximately 9.8 m/s², regardless of the mass of a freely falling object.

**2. Vertical Motion – What happens to acceleration at the highest point?**

When a ball is thrown vertically upwards, its velocity gradually decreases until it momentarily becomes zero at the highest point of its trajectory. However, does that mean its acceleration also becomes zero?

This challenge explores the difference between velocity and acceleration. The simulation illustrates the ball's upward journey and helps users understand that gravitational acceleration continues acting downwards throughout the motion, even at the highest point.

**3. Simple Pendulum – Does a heavier pendulum swing faster?**

For this experiment, users compare two simple pendulums with identical lengths but different bob masses. The challenge is to predict whether the heavier or lighter pendulum completes its oscillations faster.

The simulation demonstrates both pendulums oscillating together and displays their calculated periods.

For small-angle oscillations, the period of a simple pendulum is given by:

$T = 2\pi\sqrt{\frac{L}{g}}$

As we can see from the equation, the mass of the pendulum bob does not appear in the expression. Therefore, for equal lengths and small oscillations, both pendulums have the same period.

## 🎮 How does it work?

I designed the experience around a simple prediction-and-discovery approach.

- **Make a prediction:** Read the question and select the answer you believe is correct.
- **Lock in your answer:** Submit your prediction to activate the corresponding simulation.
- **Observe the experiment:** Watch the animation and compare what happens with your initial assumption.
- **Understand the science:** Read the explanations under *What you believed* and *What is true* to understand the underlying physics.
- **Move forward:** Continue to the next challenge and test your understanding of another concept.
- **Review your performance:** At the end, receive a score out of three, along with a breakdown of your answers.

There is also a replay option for each simulation, allowing users to observe the experiment again without restarting the entire activity.

## ✨ Key Features

- Three interactive physics challenges covering free fall, vertical motion and simple pendulum oscillations.
- Animated visual demonstrations that make abstract physics concepts easier to understand.
- Immediate feedback after submitting an answer.
- Clear explanations distinguishing common misconceptions from scientifically correct interpretations.
- A progress indicator to track the user's position across the three challenges.
- A scoring system with different result titles based on performance.
- An option to download a personalised result card as a PNG image.
- Keyboard support for selecting answers using **1, 2 and 3**, submitting with **Enter**, and progressing through the challenges.
- A responsive interface designed to work across different screen sizes.

## 💻 Technologies Used

I built this project using fundamental web technologies:

- **HTML5** – For the structure and organisation of the application.
- **CSS3** – For the visual design, responsive layout, animations and interface styling.
- **JavaScript (Vanilla JS)** – For the interactive logic, physics calculations, simulations, scoring system and user interactions.
- **HTML Canvas API** – For generating and downloading the final result card.

One of the things I particularly wanted to achieve was keeping the project lightweight and self-contained. The entire application is contained in a single HTML file, with CSS and JavaScript embedded directly into it. There are no external frameworks, libraries or CDNs required.

## 🚀 How to Run

Getting started is very straightforward:

1. Download the HTML file from this repository.
2. Locate the downloaded file on your computer.
3. Open it using any modern web browser, such as Google Chrome, Microsoft Edge or Firefox.
4. Start exploring the challenges and testing your understanding of physics!

No installation, server setup or internet connection is required. The application runs locally in your browser.

## 🎯 The Bigger Idea

For me, this project is a small example of how interactive technology can make science education more engaging and accessible. Physics is often perceived as a subject that involves complicated equations and lengthy numerical problems, but many of its fundamental ideas can be understood much more intuitively through observation, experimentation and visualisation.

I hope to expand this concept with more challenges covering other areas of Physics and eventually develop a broader collection of interactive learning experiences.

**The goal is simple: make learners question what they think they know, observe what actually happens, and understand the science behind it.**

---

**Built with curiosity, physics and a little bit of code.** ⚛️

© 2026 Pariton Langpoklakpam. All rights reserved. Created for the Embarko Student Challenge.
