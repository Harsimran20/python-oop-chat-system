# 💬 Chat Room Application (Python)

A simple object-oriented **Python chat room simulation** that demonstrates user interaction, message handling, and chat history management using clean and readable class design.

---

## 📌 Features

- 👤 User creation with unique usernames  
- 🏠 Chat room creation and management  
- ➕ Users can join and leave chat rooms  
- ✉️ Users can send messages  
- 🕒 Messages include timestamps  
- 📜 Chat history display with formatted output  

---

## 🧱 Project Structure

The application consists of the following core classes:

### 👤 `User`
- Represents a chat participant
- Can send messages to a chat room

### ✉️ `Message`
- Stores message content
- Tracks sender and timestamp
- Formats output for display

### 🏠 `ChatRoom`
- Manages users in the room
- Stores chat history
- Controls message flow and access

---

## 🚀 How It Works

1. Create users
2. Create a chat room
3. Users join the chat room
4. Users send messages
5. Chat history is displayed
6. Users leave the chat room

---

## 🧪 Example Usage

```python
user1 = User("Alice")
user2 = User("Bob")

chatroom = ChatRoom("General")

chatroom.join(user1)
chatroom.join(user2)

user1.send_message(chatroom, "Hello everyone!")

user2.send_message(chatroom, "Hi Alice!")

chatroom.view_chat_history()

chatroom.leave(user1)
chatroom.leave(user2)

🖥️ Sample Output
Alice joined the chatroom.
Bob joined the chatroom.

--- Chat History (General) ---
[2025-01-01 12:00:01] Alice: Hello everyone!
[2025-01-01 12:00:05] Bob: Hi Alice!

Alice left the chatroom.
Bob left the chatroom.

⚙️ Requirements

🐍 Python 3.x

No external libraries required

📚 Concepts Demonstrated

Object-Oriented Programming (OOP)

Class relationships and data encapsulation

Timestamps with datetime

Clean console output formatting

✅ Possible Enhancements

🔒 User authentication

💾 Persistent storage (files or database)

🌐 Networking support

🖼️ GUI or web interface

