# 📝 Todo List App with Persistence

## 📌 Overview

The **Todo List App with Persistence** is an advanced version of a todo list web application built using **HTML, CSS, and JavaScript**. Users can add tasks, mark them as completed, delete tasks, and have their todo list persist across sessions using **localStorage**.

This project is perfect for beginners to practice **DOM manipulation**, **event handling**, **state management**, and **localStorage usage** in JavaScript.

---

## 🧩 Features

* Add new todos
* Mark todos as completed
* Delete individual todos
* Save and retrieve todos from localStorage
* Todo state (checked/unchecked) persists across page reloads

---

## 🛠️ Technologies Used

* HTML5
* CSS3
* JavaScript (DOM Manipulation, localStorage)
* Font Awesome (for delete icons)

---

## ⚙️ How It Works

1. **Adding Todos:**

   * User enters text in the input field and clicks **Add Todo**
   * A todo object is created with text, unique number, and checked status
   * The todo is added to the DOM and the todo list array
2. **Marking Completed:**

   * Clicking the checkbox toggles the `checked` class on the label
   * Updates the `isChecked` property in the todo object
3. **Deleting Todos:**

   * Clicking the delete icon removes the todo from the DOM and the todo list array
4. **Persistence:**

   * Clicking **Save Todo** stores the todo list array in localStorage
   * On page reload, todos are retrieved from localStorage and rendered with their checked state

---

## 📂 Project Structure

```
todo-list-persistence-app/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

---

## 🧪 JavaScript Logic

```js
function onTodoStatusChange(checkboxId, labelId, todoId) {
    let labelElement = document.getElementById(labelId);
    labelElement.classList.toggle("checked");
    let todoObjIndex = todoList.findIndex(eachTodo => "todo" + eachTodo.uniqueNo === todoId);
    todoList[todoObjIndex].isChecked = !todoList[todoObjIndex].isChecked;
}
```

---

## 📚 Concepts Covered

* DOM element creation (`createElement`, `appendChild`)
* Event handling (`onclick` for checkboxes and delete icons)
* State management for todos (`isChecked` property)
* Persistence using localStorage (`setItem`, `getItem`)
* Maintaining unique IDs for each todo

---

## 🚀 Future Improvements

* Edit existing todos
* Add due dates and priorities
* Filter todos (completed/pending)
* Drag-and-drop reordering of todos
* Auto-save on add, delete, or toggle

---

## 👩‍💻 Author

Created as a practice project to strengthen **JavaScript fundamentals**, **DOM manipulation**, and **localStorage usage**.

---

⭐ If you find this project useful, feel free to star the repository!
