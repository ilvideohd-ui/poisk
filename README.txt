GUI-приложения «GitHub User Finder» на Python с использованием библиотеки tkinter для интерфейса, requests для работы с GitHub API и json для сохранения избранных пользователей.

1. Установка библиотек
pip install requests tkcalendar
2. Код приложения
import tkinter as tk
from tkinter import ttk, messagebox
import requests
import json

class GitHubUserFinderApp:
    def __init__(self, root):
        self.root = root
        self.root.title("GitHub User Finder")
        self.root.geometry("600x500")

        self.favorites = self.load_favorites()

        # --- Виджеты ---
        # Поле поиска
        ttk.Label(root, text="Имя пользователя GitHub:").pack(pady=10)
        self.search_entry = ttk.Entry(root, width=40)
        self.search_entry.pack(pady=5)

        # Кнопка поиска
        ttk.Button(root, text="Найти", command=self.search_user).pack(pady=5)

        # Результаты поиска
        self.results_frame = ttk.Frame(root)
        self.results_frame.pack(pady=10, fill=tk.BOTH, expand=True)

        # Избранное
        ttk.Label(root, text="Избранное:").pack(pady=5)
        self.favorites_listbox = tk.Listbox(root, width=60, height=10)
        self.favorites_listbox.pack(pady=5)

        # Кнопки избранного
        ttk.Button(root, text="Добавить в избранное", command=self.add_to_favorites).pack(pady=5)
        ttk.Button(root, text="Удалить из избранного", command=self.remove_from_favorites).pack(pady=5)

    def search_user(self):
        username = self.search_entry.get().strip()
        
        if not username:
            messagebox.showerror("Ошибка", "Поле поиска не должно быть пустым!")
            return

        url = f"https://api.github.com/users/{username}"
        
        try:
            response = requests.get(url)
            if response.status_code == 200:
                user_data = response.json()
                self.display_user(user_data)
            else:
                messagebox.showerror("Ошибка", f"Пользователь {username} не найден.")
                self.clear_results()
        except Exception as e:
            messagebox.showerror("Ошибка", f"Не удалось выполнить запрос: {e}")

    def display_user(self, user_data):
        self.clear_results()
        
        # Отображение информации о пользователе
        ttk.Label(self.results_frame, text=f"Имя: {user_data.get('name', 'Нет данных')}", font=("Arial", 12)).pack(anchor='w')
        ttk.Label(self.results_frame, text=f"Логин: {user_data.get('login')}", font=("Arial", 12)).pack(anchor='w')
        
        if user_data.get('avatar_url'):
            # Для простоты — просто текстовая ссылка на аватар
            ttk.Label(self.results_frame, text=f"Аватар: {user_data['avatar_url']}", font=("Arial", 10)).pack(anchor='w')
        
        ttk.Label(self.results_frame, text="-"*40).pack(pady=5)
        
    def clear_results(self):
        for widget in self.results_frame.winfo_children():
            widget.destroy()

    def add_to_favorites(self):
        username = self.search_entry.get().strip()
        
        if not username:
            messagebox.showerror("Ошибка", "Сначала найдите пользователя!")
            return

        if username in self.favorites:
            messagebox.showinfo("Информация", "Пользователь уже в избранном.")
            return

        self.favorites.append(username)
        self.save_favorites()
        self.update_favorites_listbox()

    def remove_from_favorites(self):
        selected = self.favorites_listbox.curselection()
        
        if not selected:
            messagebox.showerror("Ошибка", "Выберите пользователя для удаления.")
            return

        username = self.favorites_listbox.get(selected[0])
        
        if username in self.favorites:
            self.favorites.remove(username)
            self.save_favorites()
            self.update_favorites_listbox()

    def update_favorites_listbox(self):
        self.favorites_listbox.delete(0, tk.END)
        
        for fav in self.favorites:
            self.favorites_listbox.insert(tk.END, fav)

    def save_favorites(self):
        with open("favorites.json", "w", encoding="utf-8") as f:
            json.dump(self.favorites, f, ensure_ascii=False, indent=4)

    def load_favorites(self):
        try:
            with open("favorites.json", "r", encoding="utf-8") as f:
                return json.load(f)
        except FileNotFoundError:
            return []

if __name__ == "__main__":
    root = tk.Tk()
    app = GitHubUserFinderApp(root)
    app.update_favorites_listbox()  # Загрузка избранного при старте
    root.mainloop()
3. Как это работает
Поиск пользователя: Введите имя пользователя GitHub и нажмите «Найти». Если пользователь существует, отобразятся его имя и логин.
Избранное: После успешного поиска можно добавить пользователя в избранное. Логин сохранится в файл favorites.json.
Список избранного: Все избранные пользователи отображаются в отдельном списке. Можно удалять их оттуда.
Проверка ввода: Если поле поиска пустое — появится сообщение об ошибке.
Сохранение данных: Избранные пользователи сохраняются в favorites.json и загружаются при запуске программы.
4. (Опционально) Git
Если хотите использовать Git для контроля версий:

Инициализируйте репозиторий в папке проекта:
git init
git add .
git commit -m "Initial commit"
Создайте .gitignore с содержимым:
*.pyc
__pycache__/
Для бэкапа или совместной работы подключите удалённый репозиторий (например, на GitHub).