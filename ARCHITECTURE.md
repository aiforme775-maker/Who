# Application Architecture Diagram
# رسم توضيحي لهيكل التطبيق

This document provides a visual representation of the project's architecture. The diagram below illustrates how the components, hooks, and services are interconnected, showing the flow of data and function calls throughout the application.

الوثيقة دي بتقدم تمثيل مرئي لهيكل المشروع. الرسم التوضيحي اللي تحت بيبين إزاي المكونات (components)، الـ hooks، والخدمات (services) متصلة ببعضها، وبيوضح تدفق البيانات واستدعاء الدوال في التطبيق.

```mermaid
graph TD
    subgraph "Browser"
        localStorage[("localStorage")]
    end

    subgraph "Services"
        TodoService["TodoService.ts<br>loadTodos()<br>saveTodos()"]
    end

    subgraph "Hooks"
        useTodos["useTodos.ts<br>manages todo state<br>handleAddTodo()<br>handleDeleteTodo()<br>..."]
    end

    subgraph "Data Types"
        Types["types.ts<br>Todo Interface"]
    end

    subgraph "UI Components"
        App["App.tsx<br>(Main Component)"]
        Header["Header.tsx"]
        TodoForm["TodoForm.tsx"]
        TodoList["TodoList.tsx"]
        TodoItem["TodoItem.tsx"]
        Spinner["Spinner.tsx"]
    end

    %% Connections
    App --> Header
    App --> TodoForm
    App --> TodoList
    App --> Spinner
    App --> useTodos

    TodoList --> TodoItem

    useTodos --> TodoService

    TodoService --> localStorage

    Types --> TodoService
    Types --> useTodos
    Types --> TodoList
    Types --> TodoItem
```

---

### Explanation of the Diagram
### شرح الرسم التوضيحي

1.  **`App.tsx` (The Core):**
    *   This is the main component that acts as the entry point of our application.
    *   It brings together all other UI components: `Header`, `TodoForm`, `TodoList`, and `Spinner`.
    *   It uses the `useTodos` custom hook to get the application state (the list of todos) and the functions to manage that state.

    **`App.tsx` (المكون الأساسي):**
    *   ده المكون الرئيسي اللي بيشتغل كنقطة بداية للتطبيق.
    *   بيجمع كل مكونات واجهة المستخدم التانية: `Header`, `TodoForm`, `TodoList`, `Spinner`.
    *   بيستخدم الـ custom hook اللي اسمه `useTodos` عشان ياخد حالة التطبيق (قائمة الـ todos) والدوال اللي بتدير الحالة دي.

2.  **`useTodos.ts` (The Brain):**
    *   This custom hook is the "brain" of the application. It holds all the logic for managing the todos (adding, deleting, editing, etc.).
    *   It communicates with `TodoService.ts` to load the todos from and save them to the browser's `localStorage`.

    **`useTodos.ts` (العقل المدبر):**
    *   الـ custom hook ده هو "العقل" بتاع التطبيق. بيحتوي على كل المنطق الخاص بإدارة الـ todos (الإضافة، الحذف، التعديل، إلخ).
    *   بيتواصل مع `TodoService.ts` عشان يحمل الـ todos من الـ `localStorage` بتاعة المتصفح ويحفظها فيه.

3.  **`TodoService.ts` (The Storage Manager):**
    *   This service is responsible for one thing only: interacting with the browser's `localStorage`.
    *   It provides functions (`loadTodos`, `saveTodos`) that the `useTodos` hook can call without needing to know the details of how the storage works.

    **`TodoService.ts` (مدير التخزين):**
    *   الخدمة دي مسؤولة عن حاجة واحدة بس: التعامل مع الـ `localStorage` بتاعة المتصفح.
    *   بتوفر دوال (`loadTodos`, `saveTodos`) يقدر الـ `useTodos` hook يستخدمها من غير ما يحتاج يعرف تفاصيل طريقة عمل التخزين.

4.  **UI Components (The Visuals):**
    *   `Header`, `TodoForm`, `TodoList`, and `Spinner` are all "presentational" components. They receive data and functions as props from `App.tsx` and render the UI.
    *   `TodoList` is a special case because it also acts as a parent component for `TodoItem`. It maps over the list of todos and renders a `TodoItem` for each one, passing down the necessary data and functions.

    **مكونات واجهة المستخدم (الجزء المرئي):**
    *   `Header`, `TodoForm`, `TodoList`, `Spinner` كلها مكونات "عرض" (presentational). بتاخد البيانات والدوال كـ props من `App.tsx` وبتعرض واجهة المستخدم.
    *   `TodoList` حالة خاصة شوية لأنها بتشتغل كمكون أب لـ `TodoItem`. بتلف على قائمة الـ todos وبتعرض `TodoItem` لكل واحد، وبتبعتله البيانات والدوال اللازمة.

5.  **`types.ts` (The Blueprint):**
    *   This file provides the `Todo` interface, which acts as a blueprint or a contract for what a "todo" object looks like.
    *   It's used by the service, the hook, and the components to ensure that everyone is working with the same data structure, preventing bugs and inconsistencies.

    **`types.ts` (المخطط):**
    *   الملف ده بيوفر الواجهة (interface) بتاعة `Todo`، اللي بتشتغل كمخطط أو عقد لشكل الـ "todo" object.
    *   بيتم استخدامه عن طريق الخدمة، الـ hook، والمكونات عشان يضمنوا إن كلهم بيشتغلوا بنفس هيكل البيانات، وده بيمنع الأخطاء وعدم التوافق.
