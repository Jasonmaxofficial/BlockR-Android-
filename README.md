# BLOCKR

BlockR is an Android app designed to help people control their screen time by blocking access to selected social media apps and websites once the Global Timer hits zero.

The main idea behind BlockR is to make it harder for users to waste too much time on social media by introducing time limits and an accountability system using a Friend PIN.

## APP FUNCTIONS

### 1. Global Timer

- BlockR has a Global Timer which is shared across all restricted apps.
- Once the timer hits zero, the restricted apps are automatically closed.
- If the user tries to open them again, a restriction overlay will appear.
- The overlay contains a stop sign at the top, the message "Your time is up!" in the centre and a motivational quote at the bottom.
- Users can add their own motivational quotes, with a maximum of 10 quotes.

### 2. Restricted Apps and Websites

Users can choose which apps they want BlockR to restrict.

There is also an option to add specific websites that they don't want to access.

## MAIN SCREEN

When BlockR is opened, the user is presented with one main screen containing 3 buttons.

### Button 1: Add Time / Reduce Time

This allows the user to manage their Global Timer.

The available time options are:

- 30 minutes
- 1 hour
- 1 hour 30 minutes
- 2 hours
- 3 hours

Users cannot enter a custom time. They have to choose from the available options, with 3 hours being the maximum.

### Button 2: Add Motivational Quotes

This allows users to add and manage their own motivational quotes.

- A maximum of 10 quotes can be saved.
- The quotes will be displayed on the restriction overlay once the timer hits zero.

### Button 3: Edit Restricted Apps

This allows users to add or remove apps they want BlockR to restrict.

There is also an option to manage restricted websites.

## FRIEND PIN SYSTEM

One of the main features of BlockR is the Friend PIN system.

The idea is to make sure that the user cannot easily change their restrictions whenever they feel like it.

### Setting up the Friend PIN

- There is a settings icon (gear icon) at the top-right corner of the main screen.
- When pressed, it shows an option called "Enter Friend PIN".
- The user is then prompted to give their phone to a friend.
- The friend sets a PIN of their choice.
- Once the PIN is set, BlockR automatically returns to the main screen.

### How the PIN works

Once a Friend PIN has been set:

- Changing the Global Timer requires the Friend PIN.
- Editing restricted apps also requires the PIN.
- Changing other protected settings requires the PIN.
- Adding motivational quotes is the only exception and does not require the PIN.

### Removing the Friend PIN

There is an option in Settings to remove the Friend PIN.

However, the user must enter the existing PIN correctly before it can be removed.

## APP DELETION PROTECTION

BlockR is designed to make uninstalling the app difficult while the Friend PIN is active.

The goal is to prevent users from simply deleting BlockR whenever they want to bypass their restrictions.

Removing the Friend PIN requires the correct PIN to be entered first.

## DEVELOPMENT

BlockR is my second Android Studio project, built using Kotlin.

I used AI tools to help a little with the coding process, but I was responsible for the idea, planning, design decisions and deciding how I wanted the app to work.

While working on this project, I also got to learn more about Kotlin and how Android applications work.

i also understood how to apply knowledge for CS like design structures and many more.
