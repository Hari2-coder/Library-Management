# Library Management System

A simple Java console application to manage a library's books and users.

## Features

- Add books and users (sample data included)
- Display all books with their status (Available/Issued)
- Issue a book to a user by title and user ID
- Return a book by title
- Menu-driven interface

## How to Run

1. **Compile all Java files:**
    javac Main.java Library.java Book.java User.java

2. **Run the program:**
    java Main

## Usage

- **Display Books:** Shows all books and their status.
- **Issue Book:** Enter the book title and user ID to issue a book.
- **Return Book:** Enter the book title to return it.
- **Exit:** Quit the application.

## File Structure

- `Main.java` - Entry point and menu logic
- `Library.java` - Library management (books and users)
- `Book.java` - Book model
- `User.java` - User model

## Example


--- Library Management System ---
1. Display Books
2. Issue Book
3. Return Book
4. Exit
Enter choice: 1
The Alchemist by Paulo Coelho (Available)
1984 by George Orwell (Available)
Clean Code by Robert C. Martin (Available)