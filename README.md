import logging
import sqlite3
import datetime
import random
import json
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, CallbackQueryHandler, ContextTypes, MessageHandler, filters
from enum import Enum

logging.basicConfig(
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    level=logging.INFO
)
logger = logging.getLogger(__name__)

BOT_TOKEN = "7985383956:AAHyeeuyKTT5DEL-EbQ4aNK_0KtryD1_BlA"

# Ваш Telegram username
YOUR_USERNAME = "@osape"

# Состояния для машины состояний
class UserState(Enum):
    MAIN_MENU = 0
    ADD_HW_SUBJECT = 1
    ADD_HW_TASK = 2
    ADD_HW_DEADLINE = 3
    ADD_NOTE_TITLE = 4
    ADD_NOTE_CONTENT = 5
    ADD_SCHEDULE_DAY = 6
    ADD_SCHEDULE_SUBJECT = 7
    ADD_SCHEDULE_TIME = 8
    EDIT_HW = 9
    VIEW_STATS = 10
    ADD_GOAL_TEXT = 11
    ADD_GOAL_DEADLINE = 12
    ASK_QUESTION = 13
    ADD_SCHEDULE_CLASS = 14  # Для добавления урока в расписание
    CHAT_MESSAGE = 15        # Для отправки сообщений в чат
    CHAT_REPLY = 16          # Для ответов на сообщения
    EDIT_SCHEDULE = 17       # Для редактирования расписания

user_states = {}

# Смайлики для чата
CHAT_EMOJIS = {
    "привет": ["👋", "😊", "🙌"],
    "задание": ["📝", "📚", "✏️"],
    "учеба": ["🎓", "📖", "🧠"],
    "отлично": ["👍", "🌟", "💯"],
    "вопрос": ["❓", "🤔", "💭"],
    "помощь": ["🆘", "💡", "🙏"],
    "спасибо": ["🙏", "😊", "💝"],
    "расписание": ["📅", "🗓️", "⏰"],
    "таймер": ["⏱️", "⏰", "🕒"],
    "цель": ["🎯", "🏆", "⭐"],
    "отдых": ["☕", "🎮", "😴"],
    "ура": ["🎉", "🥳", "✨"],
    "грустно": ["😢", "😔", "☹️"],
    "смех": ["😂", "🤣", "😆"],
    "любовь": ["❤️", "💖", "😍"],
}

# Теги для чата
CHAT_TAGS = {
    "вопрос": "#вопрос",
    "помощь": "#помощь",
    "идея": "#идея",
    "обсуждение": "#обсуждение",
    "учеба": "#учеба",
    "домашка": "#домашка",
    "расписание": "#расписание",
    "совет": "#совет",
    "мотивация": "#мотивация",
    "отдых": "#отдых",
}

def init_db():
    try:
        conn = sqlite3.connect('students.db', check_same_thread=False)
        cursor = conn.cursor()
        
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS homework (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                user_id INTEGER NOT NULL,
                subject TEXT NOT NULL,
                task TEXT NOT NULL,
                deadline TEXT NOT NULL,
                created_at TEXT NOT NULL,
                completed BOOLEAN DEFAULT FALSE,
                priority INTEGER DEFAULT 1,
                tags TEXT DEFAULT '',
                estimated_time INTEGER DEFAULT 60
            )
        ''')
        
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS notes (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                user_id INTEGER NOT NULL,
                title TEXT NOT NULL,
                content TEXT NOT NULL,
                created_at TEXT NOT NULL,
                category TEXT DEFAULT 'general'
            )
        ''')
        
        # Обновленная таблица расписания - теперь для пользователей
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS schedule (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                user_id INTEGER NOT NULL,
                day_of_week TEXT NOT NULL,
                subject TEXT NOT NULL,
                time TEXT NOT NULL,
                room TEXT,
                teacher TEXT,
                emoji TEXT DEFAULT '📚'
            )
        ''')
        
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS goals (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                user_id INTEGER NOT NULL,
                goal_text TEXT NOT NULL,
                deadline TEXT,
                completed BOOLEAN DEFAULT FALSE,
                created_at TEXT NOT NULL
            )
        ''')
        
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS study_sessions (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                user_id INTEGER NOT NULL,
                subject TEXT NOT NULL,
                duration INTEGER NOT NULL,
                date TEXT NOT NULL,
                notes TEXT
            )
        ''')
        
        # Таблица для вопросов пользователей
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS user_questions (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                from_user_id INTEGER NOT NULL,
                from_username TEXT,
                from_name TEXT,
                question TEXT NOT NULL,
                created_at TEXT NOT NULL,
                status TEXT DEFAULT 'pending'
            )
        ''')
        
        # Новая таблица для чата
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS chat_messages (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                user_id INTEGER NOT NULL,
                username TEXT,
                full_name TEXT,
                message TEXT NOT NULL,
                tags TEXT,
                reply_to INTEGER DEFAULT NULL,
                likes INTEGER DEFAULT 0,
                created_at TEXT NOT NULL,
                is_anonymous BOOLEAN DEFAULT FALSE
            )
        ''')
        
        # Таблица для участников чата
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS chat_participants (
                user_id INTEGER PRIMARY KEY,
                username TEXT,
                full_name TEXT,
                joined_at TEXT NOT NULL,
                message_count INTEGER DEFAULT 0,
                last_seen TEXT
            )
        ''')
        
        conn.commit()
        conn.close()
        logger.info("База данных инициализирована")
    except Exception as e:
        logger.error(f"Ошибка БД: {e}")

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user = update.effective_user
    user_id = user.id
    user_states[user_id] = UserState.MAIN_MENU
    
    # Регистрируем пользователя в чате
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute('''
            INSERT OR REPLACE INTO chat_participants 
            (user_id, username, full_name, joined_at, last_seen) 
            VALUES (?, ?, ?, ?, ?)
        ''', (user_id, user.username, user.full_name, 
              datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
              datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")))
        conn.commit()
        conn.close()
    except Exception as e:
        logger.error(f"Ошибка регистрации в чате: {e}")
    
    welcome_text = f"""
📚 <b>Умный Организатор + Чат</b>

👋 Привет, {user.first_name}! Я помогу тебе организовать учебный процесс и общаться с другими учениками.

✨ <b>Основные функции:</b>

📝 <b>Управление заданиями</b> - планирование и отслеживание ДЗ
📅 <b>Моё расписание</b> - создай своё уникальное расписание
💬 <b>Общий чат</b> - общайся, задавай вопросы, делись идеями
🎯 <b>Учебные цели</b> - долгосрочное планирование успехов
⏱️ <b>Таймер учебы</b> - техника Pomodoro для концентрации
📊 <b>Статистика</b> - анализ учебного прогресса
✏️ <b>Заметки</b> - хранение важной информации
💭 <b>Личные вопросы</b> - задать вопрос создателю бота

Выбери нужный раздел:
    """
    
    keyboard = [
        [InlineKeyboardButton("📝 Добавить задание", callback_data="add_hw"),
         InlineKeyboardButton("📚 Мои задания", callback_data="list_hw")],
        [InlineKeyboardButton("📅 Моё расписание", callback_data="my_schedule"),
         InlineKeyboardButton("💬 Общий чат", callback_data="chat_main")],
        [InlineKeyboardButton("🎯 Учебные цели", callback_data="goals"),
         InlineKeyboardButton("⏱️ Таймер учебы", callback_data="timer")],
        [InlineKeyboardButton("📊 Статистика", callback_data="stats"),
         InlineKeyboardButton("✏️ Заметки", callback_data="notes")],
        [InlineKeyboardButton("💭 Личные вопросы", callback_data="ask_question")]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    
    await update.message.reply_text(welcome_text, parse_mode='HTML', reply_markup=reply_markup)

async def main_menu(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    user_states[user_id] = UserState.MAIN_MENU
    
    keyboard = [
        [InlineKeyboardButton("📝 Добавить задание", callback_data="add_hw"),
         InlineKeyboardButton("📚 Мои задания", callback_data="list_hw")],
        [InlineKeyboardButton("📅 Моё расписание", callback_data="my_schedule"),
         InlineKeyboardButton("💬 Общий чат", callback_data="chat_main")],
        [InlineKeyboardButton("🎯 Учебные цели", callback_data="goals"),
         InlineKeyboardButton("⏱️ Таймер учебы", callback_data="timer")],
        [InlineKeyboardButton("📊 Статистика", callback_data="stats"),
         InlineKeyboardButton("✏️ Заметки", callback_data="notes")],
        [InlineKeyboardButton("💭 Личные вопросы", callback_data="ask_question")]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    
    if update.message:
        await update.message.reply_text(
            "📚 <b>Главное меню</b>\n\nВыберите раздел:",
            parse_mode='HTML',
            reply_markup=reply_markup
        )
    else:
        await update.callback_query.edit_message_text(
            "📚 <b>Главное меню</b>\n\nВыберите раздел:",
            parse_mode='HTML',
            reply_markup=reply_markup
        )

async def button_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    user_id = query.from_user.id
    await query.answer()
    
    if query.data == "add_hw":
        user_states[user_id] = UserState.ADD_HW_SUBJECT
        await query.edit_message_text(
            "📝 <b>Добавление нового задания</b>\n\n📖 Введите предмет:",
            parse_mode='HTML'
        )
    
    elif query.data == "list_hw":
        await show_homework_list(query, user_id)
    
    elif query.data == "deadlines":
        await show_deadlines(query, user_id)
    
    elif query.data == "my_schedule":
        await show_schedule_menu(query, user_id)
    
    elif query.data == "goals":
        await show_goals_menu(query, user_id)
    
    elif query.data == "timer":
        await show_timer_menu(query, user_id)
    
    elif query.data == "stats":
        await show_statistics(query, user_id)
    
    elif query.data == "notes":
        await show_notes_menu(query, user_id)
    
    elif query.data == "ask_question":
        await ask_question_menu(query, user_id)
    
    elif query.data == "send_question":
        user_states[user_id] = UserState.ASK_QUESTION
        await query.edit_message_text(
            f"💬 <b>Задайте свой вопрос</b>\n\n"
            f"Напишите ваш вопрос или сообщение для {YOUR_USERNAME}.\n"
            f"Я передам его создателю бота.\n\n"
            f"📝 <i>Просто напишите ваш вопрос в чат...</i>",
            parse_mode='HTML'
        )
    
    elif query.data == "view_questions":
        await view_my_questions(query, user_id)
    
    # Расписание
    elif query.data == "add_schedule":
        await add_schedule_day(query, user_id)
    
    elif query.data == "edit_schedule":
        await edit_schedule_menu(query, user_id)
    
    elif query.data == "clear_schedule":
        await clear_schedule_confirm(query, user_id)
    
    elif query.data == "confirm_clear_schedule":
        await clear_schedule(query, user_id)
    
    elif query.data.startswith("delete_schedule_"):
        schedule_id = int(query.data.split("_")[2])
        await delete_schedule_item(query, user_id, schedule_id)
    
    # Чат
    elif query.data == "chat_main":
        await chat_main_menu(query, user_id)
    
    elif query.data == "chat_view":
        await view_chat_messages(query, user_id)
    
    elif query.data == "chat_send":
        user_states[user_id] = UserState.CHAT_MESSAGE
        await query.edit_message_text(
            "💬 <b>Отправка сообщения в чат</b>\n\n"
            "Напишите ваше сообщение для общего чата.\n\n"
            "✨ <b>Советы:</b>\n"
            "• Используйте смайлики: 😊 📚 🎓 ⏰\n"
            "• Добавьте теги: #вопрос #помощь #обсуждение\n"
            "• Можно анонимно: напишите /anon в начале\n\n"
            "📝 <i>Просто напишите ваше сообщение...</i>",
            parse_mode='HTML'
        )
    
    elif query.data == "chat_anonymous":
        user_states[user_id] = UserState.CHAT_MESSAGE
        context.user_data['anonymous'] = True
        await query.edit_message_text(
            "👤 <b>Анонимное сообщение</b>\n\n"
            "Напишите ваше анонимное сообщение.\n"
            "Ваше имя не будет отображаться.\n\n"
            "📝 <i>Просто напишите ваше сообщение...</i>",
            parse_mode='HTML'
        )
    
    elif query.data == "chat_popular":
        await view_popular_chat_messages(query, user_id)
    
    elif query.data == "chat_my_messages":
        await view_my_chat_messages(query, user_id)
    
    elif query.data.startswith("chat_like_"):
        message_id = int(query.data.split("_")[2])
        await like_chat_message(query, user_id, message_id)
    
    elif query.data.startswith("chat_reply_"):
        message_id = int(query.data.split("_")[2])
        context.user_data['reply_to'] = message_id
        user_states[user_id] = UserState.CHAT_REPLY
        await query.edit_message_text(
            f"↩️ <b>Ответ на сообщение #{message_id}</b>\n\n"
            f"Напишите ваш ответ:\n\n"
            f"📝 <i>Просто напишите ваш ответ...</i>",
            parse_mode='HTML'
        )
    
    elif query.data.startswith("complete_"):
        parts = query.data.split("_")
        if len(parts) >= 3:
            item_type, item_id = parts[1], int(parts[2])
            if item_type == "hw":
                await complete_homework(query, user_id, item_id)
            elif item_type == "goal":
                await complete_goal(query, user_id, item_id)
    
    elif query.data.startswith("delete_"):
        parts = query.data.split("_")
        if len(parts) >= 3:
            item_type, item_id = parts[1], int(parts[2])
            if item_type == "hw":
                await delete_homework(query, user_id, item_id)
    
    elif query.data == "add_goal":
        await add_goal_start(query, user_id)
    
    elif query.data == "start_timer":
        await start_study_timer(query, user_id)
    
    elif query.data == "back_to_menu":
        await main_menu_callback(query)
    
    elif query.data == "back_to_chat":
        await chat_main_menu(query, user_id)
    
    elif query.data == "back_to_schedule":
        await show_schedule_menu(query, user_id)

async def show_schedule_menu(query, user_id):
    """Показать меню расписания пользователя"""
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute(
            "SELECT COUNT(*) FROM schedule WHERE user_id = ?",
            (user_id,)
        )
        count = cursor.fetchone()[0]
        conn.close()
        
        if count == 0:
            text = "📅 <b>Моё расписание</b>\n\n"
            text += "🗓️ Ваше расписание пока пустое.\n"
            text += "Создайте своё уникальное расписание уроков!\n\n"
            text += "✨ <b>Как это работает:</b>\n"
            text += "1. Добавьте уроки по дням недели\n"
            text += "2. Укажите предмет, время и описание\n"
            text += "3. Используйте смайлики для наглядности\n"
            text += "4. Просматривайте расписание в удобном формате"
        else:
            text = "📅 <b>Моё расписание</b>\n\n"
            text += f"✅ У вас {count} уроков в расписании\n"
            text += "Вы можете просмотреть, добавить или редактировать расписание."
        
        keyboard = [
            [InlineKeyboardButton("👁️ Просмотреть расписание", callback_data="view_schedule")],
            [InlineKeyboardButton("➕ Добавить урок", callback_data="add_schedule")],
            [InlineKeyboardButton("✏️ Редактировать", callback_data="edit_schedule")],
            [InlineKeyboardButton("🗑️ Очистить расписание", callback_data="clear_schedule")],
            [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
        ]
        
        await query.edit_message_text(text, parse_mode='HTML', reply_markup=InlineKeyboardMarkup(keyboard))
        
    except Exception as e:
        logger.error(f"Ошибка меню расписания: {e}")
        await query.edit_message_text("❌ Ошибка загрузки меню расписания")

async def add_schedule_day(query, user_id):
    """Начало добавления урока в расписание"""
    user_states[user_id] = UserState.ADD_SCHEDULE_DAY
    
    days_keyboard = [
        [InlineKeyboardButton("Понедельник", callback_data="day_понедельник")],
        [InlineKeyboardButton("Вторник", callback_data="day_вторник")],
        [InlineKeyboardButton("Среда", callback_data="day_среда")],
        [InlineKeyboardButton("Четверг", callback_data="day_четверг")],
        [InlineKeyboardButton("Пятница", callback_data="day_пятница")],
        [InlineKeyboardButton("Суббота", callback_data="day_суббота")],
        [InlineKeyboardButton("Воскресенье", callback_data="day_воскресенье")],
        [InlineKeyboardButton("🔙 Назад", callback_data="back_to_schedule")]
    ]
    
    await query.edit_message_text(
        "📅 <b>Добавление урока в расписание</b>\n\n"
        "🗓️ Выберите день недели:",
        parse_mode='HTML',
        reply_markup=InlineKeyboardMarkup(days_keyboard)
    )

async def handle_schedule_day(query, user_id, day):
    """Обработка выбора дня недели"""
    context = query.message.chat
    context.user_data['schedule_day'] = day
    user_states[user_id] = UserState.ADD_SCHEDULE_SUBJECT
    
    await query.edit_message_text(
        f"📅 <b>Добавление урока на {day}</b>\n\n"
        "📖 Введите название предмета:\n\n"
        "💡 <i>Можно добавить смайлик в начале, например: 📚 Математика</i>",
        parse_mode='HTML'
    )

async def edit_schedule_menu(query, user_id):
    """Меню редактирования расписания"""
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute(
            "SELECT * FROM schedule WHERE user_id = ? ORDER BY day_of_week, time",
            (user_id,)
        )
        schedule = cursor.fetchall()
        conn.close()
        
        if not schedule:
            await query.edit_message_text(
                "📅 <b>Редактирование расписания</b>\n\n"
                "🗓️ Ваше расписание пустое. Нечего редактировать.",
                parse_mode='HTML',
                reply_markup=InlineKeyboardMarkup([
                    [InlineKeyboardButton("➕ Добавить урок", callback_data="add_schedule")],
                    [InlineKeyboardButton("🔙 Назад", callback_data="back_to_schedule")]
                ])
            )
            return
        
        text = "✏️ <b>Редактирование расписания</b>\n\n"
        text += "📋 Выберите урок для удаления:\n\n"
        
        for item in schedule:
            text += f"🗑️ <b>{item[2]} - {item[4]}</b>\n"
            text += f"   {item[3]} {item[7] if item[7] else '📚'}\n"
            text += f"   🔑 ID: {item[0]}\n\n"
        
        keyboard = []
        for item in schedule:
            keyboard.append([
                InlineKeyboardButton(
                    f"🗑️ {item[2][:3]} {item[4]}",
                    callback_data=f"delete_schedule_{item[0]}"
                )
            ])
        
        keyboard.append([InlineKeyboardButton("🔙 Назад", callback_data="back_to_schedule")])
        
        await query.edit_message_text(text, parse_mode='HTML', reply_markup=InlineKeyboardMarkup(keyboard))
        
    except Exception as e:
        logger.error(f"Ошибка редактирования расписания: {e}")
        await query.edit_message_text("❌ Ошибка загрузки расписания")

async def delete_schedule_item(query, user_id, schedule_id):
    """Удаление урока из расписания"""
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute(
            "DELETE FROM schedule WHERE id = ? AND user_id = ?",
            (schedule_id, user_id)
        )
        conn.commit()
        conn.close()
        
        await query.edit_message_text(
            "✅ <b>Урок удален из расписания!</b>",
            parse_mode='HTML',
            reply_markup=InlineKeyboardMarkup([
                [InlineKeyboardButton("✏️ К редактированию", callback_data="edit_schedule")],
                [InlineKeyboardButton("📅 К расписанию", callback_data="my_schedule")],
                [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
            ])
        )
    except Exception as e:
        logger.error(f"Ошибка удаления урока: {e}")
        await query.edit_message_text("❌ Ошибка удаления урока")

async def clear_schedule_confirm(query, user_id):
    """Подтверждение очистки расписания"""
    await query.edit_message_text(
        "⚠️ <b>Очистка расписания</b>\n\n"
        "Вы уверены, что хотите удалить ВСЕ уроки из вашего расписания?\n\n"
        "🗑️ Это действие нельзя отменить!",
        parse_mode='HTML',
        reply_markup=InlineKeyboardMarkup([
            [InlineKeyboardButton("✅ Да, очистить всё", callback_data="confirm_clear_schedule")],
            [InlineKeyboardButton("❌ Нет, отменить", callback_data="back_to_schedule")]
        ])
    )

async def clear_schedule(query, user_id):
    """Очистка всего расписания"""
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute(
            "DELETE FROM schedule WHERE user_id = ?",
            (user_id,)
        )
        conn.commit()
        conn.close()
        
        await query.edit_message_text(
            "🗑️ <b>Расписание очищено!</b>\n\n"
            "Все уроки удалены. Вы можете создать новое расписание.",
            parse_mode='HTML',
            reply_markup=InlineKeyboardMarkup([
                [InlineKeyboardButton("➕ Создать расписание", callback_data="add_schedule")],
                [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
            ])
        )
    except Exception as e:
        logger.error(f"Ошибка очистки расписания: {e}")
        await query.edit_message_text("❌ Ошибка очистки расписания")

async def view_schedule(query, user_id):
    """Просмотр расписания пользователя"""
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute(
            "SELECT * FROM schedule WHERE user_id = ? ORDER BY "
            "CASE day_of_week "
            "WHEN 'понедельник' THEN 1 "
            "WHEN 'вторник' THEN 2 "
            "WHEN 'среда' THEN 3 "
            "WHEN 'четверг' THEN 4 "
            "WHEN 'пятница' THEN 5 "
            "WHEN 'суббота' THEN 6 "
            "WHEN 'воскресенье' THEN 7 END, time",
            (user_id,)
        )
        schedule = cursor.fetchall()
        conn.close()
        
        if not schedule:
            text = "📅 <b>Моё расписание</b>\n\n"
            text += "🗓️ Расписание пока пустое.\n"
            text += "Добавьте уроки, чтобы создать своё расписание!"
        else:
            days_order = ["понедельник", "вторник", "среда", "четверг", "пятница", "суббота", "воскресенье"]
            schedule_by_day = {day: [] for day in days_order}
            
            for item in schedule:
                day = item[2].lower()
                if day in schedule_by_day:
                    schedule_by_day[day].append(item)
            
            text = "📅 <b>Моё расписание</b>\n\n"
            
            for day in days_order:
                if schedule_by_day[day]:
                    text += f"<b>📌 {day.capitalize()}:</b>\n"
                    for lesson in schedule_by_day[day]:
                        emoji = lesson[7] if lesson[7] else '📚'
                        text += f"   {emoji} <b>{lesson[4]}</b> - {lesson[3]}"
                        if lesson[5] or lesson[6]:
                            text += " ("
                            if lesson[5]:
                                text += f"ауд. {lesson[5]}"
                            if lesson[5] and lesson[6]:
                                text += ", "
                            if lesson[6]:
                                text += f"преп. {lesson[6]}"
                            text += ")"
                        text += "\n"
                    text += "\n"
        
        keyboard = [
            [InlineKeyboardButton("➕ Добавить урок", callback_data="add_schedule")],
            [InlineKeyboardButton("✏️ Редактировать", callback_data="edit_schedule")],
            [InlineKeyboardButton("🔙 Назад", callback_data="back_to_schedule")]
        ]
        
        await query.edit_message_text(text, parse_mode='HTML', reply_markup=InlineKeyboardMarkup(keyboard))
        
    except Exception as e:
        logger.error(f"Ошибка просмотра расписания: {e}")
        await query.edit_message_text("❌ Ошибка загрузки расписания")

# ЧАТ ФУНКЦИИ
async def chat_main_menu(query, user_id):
    """Главное меню чата"""
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        
        # Обновляем последнее посещение
        cursor.execute(
            "UPDATE chat_participants SET last_seen = ? WHERE user_id = ?",
            (datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S"), user_id)
        )
        
        # Получаем статистику чата
        cursor.execute("SELECT COUNT(*) FROM chat_messages")
        total_messages = cursor.fetchone()[0]
        
        cursor.execute("SELECT COUNT(DISTINCT user_id) FROM chat_participants")
        total_participants = cursor.fetchone()[0]
        
        conn.commit()
        conn.close()
        
        text = f"""
💬 <b>Общий чат сообщества</b>

📊 <b>Статистика чата:</b>
• 📝 Сообщений: {total_messages}
• 👥 Участников: {total_participants}
• 🕒 Активность: круглосуточно

✨ <b>Возможности чата:</b>
• 💭 Общение с другими учениками
• ❓ Задавайте вопросы по учебе
• 💡 Делитесь идеями и советами
• 👍 Ставьте лайки понравившимся сообщениям
• 🔄 Отвечайте на сообщения других
• 👤 Можно писать анонимно

🎯 <b>Используйте теги для удобства:</b>
#вопрос #помощь #обсуждение #учеба #домашка
        """
        
        keyboard = [
            [InlineKeyboardButton("👁️ Читать чат", callback_data="chat_view"),
             InlineKeyboardButton("📝 Написать сообщение", callback_data="chat_send")],
            [InlineKeyboardButton("👤 Анонимно", callback_data="chat_anonymous"),
             InlineKeyboardButton("🔥 Популярные", callback_data="chat_popular")],
            [InlineKeyboardButton("📬 Мои сообщения", callback_data="chat_my_messages")],
            [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
        ]
        
        await query.edit_message_text(text, parse_mode='HTML', reply_markup=InlineKeyboardMarkup(keyboard))
        
    except Exception as e:
        logger.error(f"Ошибка меню чата: {e}")
        await query.edit_message_text("❌ Ошибка загрузки чата")

async def view_chat_messages(query, user_id, offset=0):
    """Просмотр сообщений чата"""
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        
        # Получаем последние 10 сообщений
        cursor.execute('''
            SELECT cm.*, cp.username, cp.full_name 
            FROM chat_messages cm
            LEFT JOIN chat_participants cp ON cm.user_id = cp.user_id
            ORDER BY cm.created_at DESC
            LIMIT 10 OFFSET ?
        ''', (offset,))
        
        messages = cursor.fetchall()
        conn.close()
        
        if not messages:
            text = "💬 <b>Общий чат</b>\n\n"
            text += "📭 Пока нет сообщений в чате.\n"
            text += "Будьте первым, кто напишет сообщение!"
        else:
            text = "💬 <b>Общий чат</b>\n\n"
            text += "📝 <b>Последние сообщения:</b>\n\n"
            
            for msg in messages:
                message_id = msg[0]
                user_id_msg = msg[1]
                
                # Определяем отображаемое имя
                if msg[9]:  # is_anonymous
                    author = "👤 Аноним"
                else:
                    author = f"{msg[8] if msg[8] else msg[7]}"  # full_name или username
                    if msg[7]:  # username
                        author = f"@{msg[7]}"
                
                # Добавляем теги
                message_text = msg[4]
                if msg[5]:  # tags
                    tags = json.loads(msg[5])
                    for tag in tags:
                        message_text = f"{tag} {message_text}"
                
                # Добавляем смайлики
                for word, emojis in CHAT_EMOJIS.items():
                    if word in message_text.lower():
                        message_text = message_text.replace(word, f"{word} {random.choice(emojis)}")
                
                # Форматируем сообщение
                text += f"💭 <b>{author}</b>\n"
                if msg[6]:  # reply_to
                    text += f"   ↩️ Ответ на #{msg[6]}\n"
                text += f"   {message_text}\n"
                text += f"   👍 {msg[7]} ❤️ | 🕒 {msg[8][:16]}\n"
                text += f"   🔑 ID: {message_id}\n\n"
        
        # Создаем клавиатуру с пагинацией
        keyboard = []
        
        # Кнопки для лайков и ответов
        for msg in messages[:3]:  # Только для первых 3 сообщений
            keyboard.append([
                InlineKeyboardButton(f"❤️ {msg[0]}", callback_data=f"chat_like_{msg[0]}"),
                InlineKeyboardButton(f"↩️ Ответить {msg[0]}", callback_data=f"chat_reply_{msg[0]}")
            ])
        
        # Кнопки навигации
        nav_buttons = []
        if offset > 0:
            nav_buttons.append(InlineKeyboardButton("◀️ Назад", callback_data=f"chat_page_{offset-10}"))
        if len(messages) == 10:
            nav_buttons.append(InlineKeyboardButton("Вперед ▶️", callback_data=f"chat_page_{offset+10}"))
        
        if nav_buttons:
            keyboard.append(nav_buttons)
        
        keyboard.append([
            InlineKeyboardButton("📝 Написать", callback_data="chat_send"),
            InlineKeyboardButton("🔄 Обновить", callback_data="chat_view")
        ])
        keyboard.append([InlineKeyboardButton("🔙 Назад", callback_data="chat_main")])
        
        await query.edit_message_text(text, parse_mode='HTML', reply_markup=InlineKeyboardMarkup(keyboard))
        
    except Exception as e:
        logger.error(f"Ошибка просмотра чата: {e}")
        await query.edit_message_text("❌ Ошибка загрузки чата")

async def like_chat_message(query, user_id, message_id):
    """Поставить лайк сообщению"""
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        
        # Увеличиваем счетчик лайков
        cursor.execute(
            "UPDATE chat_messages SET likes = likes + 1 WHERE id = ?",
            (message_id,)
        )
        
        # Получаем обновленное количество лайков
        cursor.execute("SELECT likes FROM chat_messages WHERE id = ?", (message_id,))
        new_likes = cursor.fetchone()[0]
        
        conn.commit()
        conn.close()
        
        await query.answer(f"❤️ Лайк добавлен! Всего лайков: {new_likes}")
        
        # Обновляем просмотр чата
        await view_chat_messages(query, user_id)
        
    except Exception as e:
        logger.error(f"Ошибка добавления лайка: {e}")
        await query.answer("❌ Ошибка добавления лайка")

async def view_popular_chat_messages(query, user_id):
    """Просмотр популярных сообщений"""
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        
        cursor.execute('''
            SELECT cm.*, cp.username, cp.full_name 
            FROM chat_messages cm
            LEFT JOIN chat_participants cp ON cm.user_id = cp.user_id
            ORDER BY cm.likes DESC, cm.created_at DESC
            LIMIT 10
        ''')
        
        messages = cursor.fetchall()
        conn.close()
        
        if not messages:
            text = "🔥 <b>Популярные сообщения</b>\n\n"
            text += "📭 Пока нет популярных сообщений."
        else:
            text = "🔥 <b>Популярные сообщения</b>\n\n"
            text += "⭐ <b>Самые залайканные сообщения:</b>\n\n"
            
            for msg in messages:
                if msg[9]:  # is_anonymous
                    author = "👤 Аноним"
                else:
                    author = f"{msg[8] if msg[8] else msg[7]}"
                    if msg[7]:
                        author = f"@{msg[7]}"
                
                message_text = msg[4]
                if len(message_text) > 100:
                    message_text = message_text[:100] + "..."
                
                text += f"❤️ <b>{msg[7]} лайков</b>\n"
                text += f"💭 {author}: {message_text}\n"
                text += f"   🕒 {msg[8][:16]} | 🔑 ID: {msg[0]}\n\n"
        
        keyboard = [
            [InlineKeyboardButton("👁️ Весь чат", callback_data="chat_view"),
             InlineKeyboardButton("📝 Написать", callback_data="chat_send")],
            [InlineKeyboardButton("🔙 Назад", callback_data="chat_main")]
        ]
        
        await query.edit_message_text(text, parse_mode='HTML', reply_markup=InlineKeyboardMarkup(keyboard))
        
    except Exception as e:
        logger.error(f"Ошибка популярных сообщений: {e}")
        await query.edit_message_text("❌ Ошибка загрузки популярных сообщений")

async def view_my_chat_messages(query, user_id):
    """Просмотр своих сообщений"""
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        
        cursor.execute('''
            SELECT * FROM chat_messages 
            WHERE user_id = ? 
            ORDER BY created_at DESC 
            LIMIT 10
        ''', (user_id,))
        
        messages = cursor.fetchall()
        conn.close()
        
        if not messages:
            text = "📬 <b>Мои сообщения</b>\n\n"
            text += "📭 Вы еще не писали сообщений в чат."
        else:
            text = "📬 <b>Мои сообщения</b>\n\n"
            text += f"📝 <b>Всего сообщений:</b> {len(messages)}\n\n"
            
            for msg in messages:
                message_text = msg[4]
                if len(message_text) > 80:
                    message_text = message_text[:80] + "..."
                
                text += f"💭 {'👤 Анонимно' if msg[9] else '📢 Открыто'}\n"
                text += f"   {message_text}\n"
                text += f"   👍 {msg[7]} ❤️ | 🕒 {msg[8][:16]}\n"
                text += f"   🔑 ID: {msg[0]}\n\n"
        
        keyboard = [
            [InlineKeyboardButton("📝 Новое сообщение", callback_data="chat_send")],
            [InlineKeyboardButton("👁️ Весь чат", callback_data="chat_view")],
            [InlineKeyboardButton("🔙 Назад", callback_data="chat_main")]
        ]
        
        await query.edit_message_text(text, parse_mode='HTML', reply_markup=InlineKeyboardMarkup(keyboard))
        
    except Exception as e:
        logger.error(f"Ошибка моих сообщений: {e}")
        await query.edit_message_text("❌ Ошибка загрузки ваших сообщений")

async def ask_question_menu(query, user_id):
    """Меню для личных вопросов"""
    text = f"""
💬 <b>Личные вопросы</b>

Здесь вы можете задать личный вопрос создателю бота {YOUR_USERNAME}.

✨ <b>Как это работает:</b>
1. Вы задаете вопрос через бота
2. Я сохраняю его и передаю создателю
3. Создатель получит уведомление
4. Ответ придет вам в личные сообщения от {YOUR_USERNAME}

Ваши вопросы остаются конфиденциальными и видны только вам и создателю бота.
    """
    
    keyboard = [
        [InlineKeyboardButton("📝 Задать вопрос", callback_data="send_question")],
        [InlineKeyboardButton("👁️ Мои вопросы", callback_data="view_questions")],
        [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
    ]
    
    await query.edit_message_text(text, parse_mode='HTML', reply_markup=InlineKeyboardMarkup(keyboard))

async def view_my_questions(query, user_id):
    """Показать вопросы пользователя"""
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute(
            """SELECT * FROM user_questions 
            WHERE from_user_id = ? 
            ORDER BY created_at DESC""",
            (user_id,)
        )
        questions = cursor.fetchall()
        conn.close()
        
        if not questions:
            text = "📭 <b>Ваши вопросы</b>\n\nУ вас пока нет отправленных вопросов."
        else:
            text = "📬 <b>Ваши вопросы</b>\n\n"
            for q in questions:
                status_icon = "🟡" if q[6] == 'pending' else "🟢"
                status_text = "Ожидает ответа" if q[6] == 'pending' else "Ответ отправлен"
                
                text += f"{status_icon} <b>Вопрос #{q[0]}</b>\n"
                text += f"📝 {q[4][:100]}{'...' if len(q[4]) > 100 else ''}\n"
                text += f"📅 {q[5]}\n"
                text += f"📊 Статус: {status_text}\n\n"
        
        keyboard = [
            [InlineKeyboardButton("📝 Новый вопрос", callback_data="send_question")],
            [InlineKeyboardButton("🔙 Назад", callback_data="ask_question")]
        ]
        
        await query.edit_message_text(text, parse_mode='HTML', reply_markup=InlineKeyboardMarkup(keyboard))
        
    except Exception as e:
        logger.error(f"Ошибка загрузки вопросов: {e}")
        await query.edit_message_text("❌ Ошибка загрузки вопросов")

async def show_homework_list(query, user_id):
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute(
            """SELECT * FROM homework 
            WHERE user_id = ? AND completed = FALSE 
            ORDER BY priority DESC, deadline""",
            (user_id,)
        )
        homework = cursor.fetchall()
        conn.close()
        
        if not homework:
            await query.edit_message_text(
                "🎉 <b>Поздравляем!</b>\n\n✨ Нет активных заданий! Можно отдохнуть.",
                parse_mode='HTML',
                reply_markup=InlineKeyboardMarkup([
                    [InlineKeyboardButton("📝 Добавить задание", callback_data="add_hw")],
                    [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
                ])
            )
            return
        
        text = "📚 <b>Ваши задания:</b>\n\n"
        for hw in homework:
            try:
                deadline = datetime.datetime.strptime(hw[4], "%d.%m.%Y")
                days_left = (deadline - datetime.datetime.now()).days
            except:
                days_left = 0
            
            priority_icons = {1: "🟢", 2: "🟡", 3: "🔴"}
            priority_icon = priority_icons.get(hw[7] if len(hw) > 7 else 1, "⚪")
            
            if days_left < 0:
                time_icon = "⏰"
            elif days_left <= 3:
                time_icon = "⚡"
            else:
                time_icon = "📅"
            
            text += f"{priority_icon} <b>{hw[2]}</b>\n"
            text += f"   ✏️ {hw[3]}\n"
            text += f"   {time_icon} {hw[4]} (осталось {days_left} дн.)\n"
            if len(hw) > 8 and hw[8]:
                text += f"   ⏱️ ~{hw[8]} мин.\n"
            text += f"   🔑 ID: {hw[0]}\n\n"
        
        keyboard = [
            [InlineKeyboardButton("📝 Добавить задание", callback_data="add_hw")],
            [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
        ]
        
        await query.edit_message_text(text, parse_mode='HTML', reply_markup=InlineKeyboardMarkup(keyboard))
        
    except Exception as e:
        logger.error(f"Ошибка показа заданий: {e}")
        await query.edit_message_text("❌ Ошибка загрузки заданий")

async def complete_homework(query, user_id, hw_id):
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute(
            "UPDATE homework SET completed = TRUE WHERE id = ? AND user_id = ?",
            (hw_id, user_id)
        )
        conn.commit()
        conn.close()
        
        await query.edit_message_text(
            "✅ <b>Отлично!</b>\n\n🎉 Задание выполнено! Так держать!",
            parse_mode='HTML',
            reply_markup=InlineKeyboardMarkup([
                [InlineKeyboardButton("📚 К заданиям", callback_data="list_hw")],
                [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
            ])
        )
    except Exception as e:
        logger.error(f"Ошибка выполнения: {e}")
        await query.edit_message_text("❌ Ошибка выполнения задания")

async def delete_homework(query, user_id, hw_id):
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute(
            "DELETE FROM homework WHERE id = ? AND user_id = ?",
            (hw_id, user_id)
        )
        conn.commit()
        conn.close()
        
        await query.edit_message_text(
            "🗑️ <b>Задание удалено!</b>",
            parse_mode='HTML',
            reply_markup=InlineKeyboardMarkup([
                [InlineKeyboardButton("📚 К заданиям", callback_data="list_hw")],
                [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
            ])
        )
    except Exception as e:
        logger.error(f"Ошибка удаления: {e}")
        await query.edit_message_text("❌ Ошибка удаления задания")

async def show_deadlines(query, user_id):
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute(
            """SELECT * FROM homework 
            WHERE user_id = ? AND completed = FALSE 
            ORDER BY deadline LIMIT 10""",
            (user_id,)
        )
        homework = cursor.fetchall()
        conn.close()
        
        if not homework:
            await query.edit_message_text(
                "🎓 <b>Отлично!</b>\n\n📅 Нет активных заданий! Можно расслабиться.",
                parse_mode='HTML',
                reply_markup=InlineKeyboardMarkup([
                    [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
                ])
            )
            return
        
        text = "⏰ <b>Ближайшие дедлайны:</b>\n\n"
        
        for hw in homework:
            try:
                deadline = datetime.datetime.strptime(hw[4], "%d.%m.%Y")
                days_left = (deadline - datetime.datetime.now()).days
                
                if days_left < 0:
                    status = "🔴 ПРОСРОЧЕНО"
                    icon = "🚨"
                elif days_left == 0:
                    status = "🟡 СЕГОДНЯ"
                    icon = "⚡"
                elif days_left <= 3:
                    status = "🟠 СКОРО"
                    icon = "🔥"
                else:
                    status = "🟢 ЕСТЬ ВРЕМЯ"
                    icon = "📋"
                    
                text += f"{icon} {status}\n"
                text += f"<b>{hw[2]}</b>\n"
                text += f"📝 {hw[3]}\n"
                text += f"📅 До: {hw[4]} ({days_left} дн.)\n\n"
            except:
                continue
        
        await query.edit_message_text(
            text, 
            parse_mode='HTML',
            reply_markup=InlineKeyboardMarkup([
                [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
            ])
        )
        
    except Exception as e:
        logger.error(f"Ошибка дедлайнов: {e}")
        await query.edit_message_text("❌ Ошибка загрузки дедлайнов")

async def show_goals_menu(query, user_id):
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute(
            "SELECT * FROM goals WHERE user_id = ? ORDER BY completed, deadline",
            (user_id,)
        )
        goals = cursor.fetchall()
        conn.close()
        
        text = "🎯 <b>Ваши учебные цели:</b>\n\n"
        
        active_goals = [g for g in goals if not g[4]]
        completed_goals = [g for g in goals if g[4]]
        
        if active_goals:
            text += "✨ <b>Активные цели:</b>\n"
            for goal in active_goals:
                text += f"   🎯 {goal[2]}\n"
                if goal[3]:
                    try:
                        deadline = datetime.datetime.strptime(goal[3], "%d.%m.%Y")
                        days_left = (deadline - datetime.datetime.now()).days
                        text += f"   📅 до {goal[3]} ({days_left} дн.)\n"
                    except:
                        text += f"   📅 до {goal[3]}\n"
                text += f"   🔑 ID: {goal[0]}\n\n"
        
        if completed_goals:
            text += "🏆 <b>Выполненные цели:</b>\n"
            for goal in completed_goals:
                text += f"   ✅ {goal[2]}\n"
        
        if not goals:
            text += "🎯 Целей пока нет.\n"
        
        keyboard = [
            [InlineKeyboardButton("➕ Новая цель", callback_data="add_goal")],
            [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
        ]
        
        await query.edit_message_text(text, parse_mode='HTML', reply_markup=InlineKeyboardMarkup(keyboard))
        
    except Exception as e:
        logger.error(f"Ошибка целей: {e}")
        await query.edit_message_text("❌ Ошибка загрузки целей")

async def add_goal_start(query, user_id):
    user_states[user_id] = UserState.ADD_GOAL_TEXT
    await query.edit_message_text(
        "🎯 <b>Новая учебная цель</b>\n\n📝 Введите описание цели:",
        parse_mode='HTML'
    )

async def complete_goal(query, user_id, goal_id):
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute(
            "UPDATE goals SET completed = TRUE WHERE id = ? AND user_id = ?",
            (goal_id, user_id)
        )
        conn.commit()
        conn.close()
        
        await query.edit_message_text(
            "✅ <b>Поздравляем!</b>\n\n🏆 Цель достигнута! Отличная работа!",
            parse_mode='HTML',
            reply_markup=InlineKeyboardMarkup([
                [InlineKeyboardButton("🎯 К целям", callback_data="goals")],
                [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
            ])
        )
    except Exception as e:
        logger.error(f"Ошибка выполнения цели: {e}")
        await query.edit_message_text("❌ Ошибка выполнения цели")

async def show_timer_menu(query, user_id):
    text = """
⏱️ <b>Таймер учебы (Техника Pomodoro)</b>

📚 Эта техника поможет сосредоточиться:

• 🕒 25 минут - интенсивная учеба
• ☕ 5 минут - короткий перерыв  
• 🔄 После 4 циклов - длинный перерыв (15-30 мин.)

<b>Команды таймера:</b>
/start_timer - начать 25-минутный сеанс
/start_break - начать перерыв
/stop_timer - остановить таймер
    """
    
    keyboard = [
        [InlineKeyboardButton("▶️ Начать учебу (25 мин)", callback_data="start_timer")],
        [InlineKeyboardButton("☕ Перерыв (5 мин)", callback_data="start_break")],
        [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
    ]
    
    await query.edit_message_text(text, parse_mode='HTML', reply_markup=InlineKeyboardMarkup(keyboard))

async def start_study_timer(query, user_id):
    await query.edit_message_text(
        "⏱️ <b>Таймер запущен!</b>\n\n📚 25 минут учебы начались. Сосредоточьтесь на задании!",
        parse_mode='HTML',
        reply_markup=InlineKeyboardMarkup([
            [InlineKeyboardButton("🔙 Назад", callback_data="timer")]
        ])
    )

async def show_statistics(query, user_id):
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        
        cursor.execute("SELECT COUNT(*) FROM homework WHERE user_id = ?", (user_id,))
        total_hw = cursor.fetchone()[0]
        
        cursor.execute("SELECT COUNT(*) FROM homework WHERE user_id = ? AND completed = TRUE", (user_id,))
        completed_hw = cursor.fetchone()[0]
        
        cursor.execute("SELECT COUNT(*) FROM goals WHERE user_id = ?", (user_id,))
        total_goals = cursor.fetchone()[0]
        
        cursor.execute("SELECT COUNT(*) FROM goals WHERE user_id = ? AND completed = TRUE", (user_id,))
        completed_goals = cursor.fetchone()[0]
        
        cursor.execute("SELECT COUNT(*) FROM notes WHERE user_id = ?", (user_id,))
        total_notes = cursor.fetchone()[0]
        
        cursor.execute("SELECT COUNT(*) FROM chat_messages WHERE user_id = ?", (user_id,))
        total_chat_messages = cursor.fetchone()[0]
        
        cursor.execute("SELECT COUNT(*) FROM schedule WHERE user_id = ?", (user_id,))
        total_schedule_items = cursor.fetchone()[0]
        
        conn.close()
        
        completion_rate = (completed_hw / total_hw * 100) if total_hw > 0 else 0
        goals_rate = (completed_goals / total_goals * 100) if total_goals > 0 else 0
        
        text = f"""
📊 <b>Ваша учебная статистика</b>

📚 <b>Задания:</b>
• 📝 Всего: {total_hw}
• ✅ Выполнено: {completed_hw}
• 📈 Прогресс: {completion_rate:.1f}%

🎯 <b>Цели:</b>  
• 🎯 Всего: {total_goals}
• 🏆 Достигнуто: {completed_goals}
• 📊 Прогресс: {goals_rate:.1f}%

✏️ <b>Заметки:</b>
• 📒 Создано: {total_notes}

📅 <b>Расписание:</b>
• 🗓️ Уроков: {total_schedule_items}

💬 <b>Чат:</b>
• 💭 Сообщений: {total_chat_messages}
        """
        
        keyboard = [[InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]]
        await query.edit_message_text(text, parse_mode='HTML', reply_markup=InlineKeyboardMarkup(keyboard))
        
    except Exception as e:
        logger.error(f"Ошибка статистики: {e}")
        await query.edit_message_text("❌ Ошибка загрузки статистики")

async def show_notes_menu(query, user_id):
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute(
            "SELECT * FROM notes WHERE user_id = ? ORDER BY created_at DESC LIMIT 10",
            (user_id,)
        )
        notes = cursor.fetchall()
        conn.close()
        
        text = "✏️ <b>Последние заметки:</b>\n\n"
        
        for note in notes:
            text += f"📌 <b>{note[2]}</b>\n"
            text += f"📝 {note[3][:100]}...\n"
            text += f"🕒 {note[4]}\n\n"
        
        if not notes:
            text += "📓 Заметок пока нет.\n"
        
        keyboard = [
            [InlineKeyboardButton("➕ Новая заметка", callback_data="add_note")],
            [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
        ]
        
        await query.edit_message_text(text, parse_mode='HTML', reply_markup=InlineKeyboardMarkup(keyboard))
        
    except Exception as e:
        logger.error(f"Ошибка заметок: {e}")
        await query.edit_message_text("❌ Ошибка загрузки заметок")

async def main_menu_callback(query):
    keyboard = [
        [InlineKeyboardButton("📝 Добавить задание", callback_data="add_hw"),
         InlineKeyboardButton("📚 Мои задания", callback_data="list_hw")],
        [InlineKeyboardButton("📅 Моё расписание", callback_data="my_schedule"),
         InlineKeyboardButton("💬 Общий чат", callback_data="chat_main")],
        [InlineKeyboardButton("🎯 Учебные цели", callback_data="goals"),
         InlineKeyboardButton("⏱️ Таймер учебы", callback_data="timer")],
        [InlineKeyboardButton("📊 Статистика", callback_data="stats"),
         InlineKeyboardButton("✏️ Заметки", callback_data="notes")],
        [InlineKeyboardButton("💭 Личные вопросы", callback_data="ask_question")]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    
    await query.edit_message_text(
        "📚 <b>Главное меню</b>\n\nВыберите раздел:",
        parse_mode='HTML',
        reply_markup=reply_markup
    )

async def handle_message(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    user = update.effective_user
    message_text = update.message.text
    current_state = user_states.get(user_id, UserState.MAIN_MENU)
    
    # Обработка расписания
    if current_state == UserState.ADD_SCHEDULE_DAY:
        # Если пользователь пишет день текстом (вместо кнопки)
        day = message_text.lower()
        valid_days = ["понедельник", "вторник", "среда", "четверг", "пятница", "суббота", "воскресенье"]
        
        if day in valid_days:
            context.user_data['schedule_day'] = day
            user_states[user_id] = UserState.ADD_SCHEDULE_SUBJECT
            await update.message.reply_text(
                f"📅 <b>Добавление урока на {day}</b>\n\n"
                "📖 Введите название предмета:\n\n"
                "💡 <i>Можно добавить смайлик в начале, например: 📚 Математика</i>",
                parse_mode='HTML'
            )
        else:
            await update.message.reply_text(
                "❌ Неверный день недели. Пожалуйста, выберите день из списка:\n"
                "Понедельник, Вторник, Среда, Четверг, Пятница, Суббота, Воскресенье"
            )
    
    elif current_state == UserState.ADD_SCHEDULE_SUBJECT:
        context.user_data['schedule_subject'] = message_text
        user_states[user_id] = UserState.ADD_SCHEDULE_TIME
        await update.message.reply_text(
            "🕒 <b>Введите время урока</b>\n\n"
            "⏰ Формат: ЧЧ:ММ (например: 08:30 или 14:00)\n"
            "💡 <i>Можно указать диапазон: 08:30-09:15</i>",
            parse_mode='HTML'
        )
    
    elif current_state == UserState.ADD_SCHEDULE_TIME:
        try:
            time_input = message_text
            # Проверяем формат времени
            if '-' in time_input:
                start_time, end_time = time_input.split('-')
                # Проверяем оба времени
                datetime.datetime.strptime(start_time.strip(), "%H:%M")
                datetime.datetime.strptime(end_time.strip(), "%H:%M")
            else:
                datetime.datetime.strptime(time_input, "%H:%M")
            
            context.user_data['schedule_time'] = time_input
            user_states[user_id] = UserState.ADD_SCHEDULE_CLASS
            
            keyboard = [
                [InlineKeyboardButton("Пропустить", callback_data="skip_room")],
                [InlineKeyboardButton("🔙 Назад", callback_data="back_to_schedule")]
            ]
            
            await update.message.reply_text(
                "🏫 <b>Дополнительная информация</b>\n\n"
                "Введите номер аудитории (например: 305) или название кабинета:\n"
                "💡 <i>Можно пропустить, нажав кнопку ниже</i>",
                parse_mode='HTML',
                reply_markup=InlineKeyboardMarkup(keyboard)
            )
            
        except ValueError:
            await update.message.reply_text(
                "❌ Неверный формат времени.\n"
                "Используйте ЧЧ:ММ (например: 08:30) или диапазон ЧЧ:ММ-ЧЧ:ММ (например: 08:30-09:15)"
            )
    
    elif current_state == UserState.ADD_SCHEDULE_CLASS:
        context.user_data['schedule_room'] = message_text if message_text.lower() != "пропустить" else None
        
        keyboard = [
            [InlineKeyboardButton("Пропустить", callback_data="skip_teacher")],
            [InlineKeyboardButton("🔙 Назад", callback_data="back_to_schedule")]
        ]
        
        await update.message.reply_text(
            "👨‍🏫 <b>Учитель/Преподаватель</b>\n\n"
            "Введите имя учителя или преподавателя:\n"
            "💡 <i>Можно пропустить, нажав кнопку ниже</i>",
            parse_mode='HTML',
            reply_markup=InlineKeyboardMarkup(keyboard)
        )
        
        user_states[user_id] = UserState.MAIN_MENU  # Следующий шаг будет обработан отдельно
    
    # Обработка чата
    elif current_state == UserState.CHAT_MESSAGE:
        await send_chat_message(update, context, user_id, user, message_text)
        user_states[user_id] = UserState.MAIN_MENU
    
    elif current_state == UserState.CHAT_REPLY:
        reply_to = context.user_data.get('reply_to')
        await send_chat_message(update, context, user_id, user, message_text, reply_to)
        user_states[user_id] = UserState.MAIN_MENU
        context.user_data.pop('reply_to', None)
    
    # Обработка домашних заданий
    elif current_state == UserState.ADD_HW_SUBJECT:
        context.user_data['hw_subject'] = message_text
        user_states[user_id] = UserState.ADD_HW_TASK
        await update.message.reply_text("📝 Теперь введите описание задания:")
    
    elif current_state == UserState.ADD_HW_TASK:
        context.user_data['hw_task'] = message_text
        user_states[user_id] = UserState.ADD_HW_DEADLINE
        await update.message.reply_text("📅 Введите срок (ДД.ММ.ГГГГ):")
    
    elif current_state == UserState.ADD_HW_DEADLINE:
        try:
            subject = context.user_data['hw_subject']
            task = context.user_data['hw_task']
            deadline = message_text
            
            datetime.datetime.strptime(deadline, "%d.%m.%Y")
            
            conn = sqlite3.connect('students.db')
            cursor = conn.cursor()
            cursor.execute(
                "INSERT INTO homework (user_id, subject, task, deadline, created_at) VALUES (?, ?, ?, ?, ?)",
                (user_id, subject, task, deadline, datetime.datetime.now().strftime("%d.%m.%Y %H:%M"))
            )
            conn.commit()
            conn.close()
            
            user_states[user_id] = UserState.MAIN_MENU
            context.user_data.clear()
            
            await update.message.reply_text(
                f"✅ <b>Отлично!</b>\n\n📝 Задание добавлено!\n📖 <b>{subject}</b>\n📋 {task}\n📅 Срок: {deadline}",
                parse_mode='HTML',
                reply_markup=InlineKeyboardMarkup([
                    [InlineKeyboardButton("📚 К заданиям", callback_data="list_hw")],
                    [InlineKeyboardButton("🏠 Главное меню", callback_data="back_to_menu")]
                ])
            )
            
        except ValueError:
            await update.message.reply_text("❌ Неверный формат даты! Используйте ДД.ММ.ГГГГ")
        except Exception as e:
            await update.message.reply_text("❌ Ошибка добавления задания")
    
    elif current_state == UserState.ADD_GOAL_TEXT:
        context.user_data['goal_text'] = message_text
        user_states[user_id] = UserState.ADD_GOAL_DEADLINE
        await update.message.reply_text("📅 Введите срок цели (ДД.ММ.ГГГГ) или 'нет':")
    
    elif current_state == UserState.ADD_GOAL_DEADLINE:
        try:
            goal_text = context.user_data['goal_text']
            deadline = None
            
            if message_text.lower() != 'нет':
                datetime.datetime.strptime(message_text, "%d.%m.%Y")
                deadline = message_text
            
            conn = sqlite3.connect('students.db')
            cursor = conn.cursor()
            cursor.execute(
                "INSERT INTO goals (user_id, goal_text, deadline, created_at) VALUES (?, ?, ?, ?)",
                (user_id, goal_text, deadline, datetime.datetime.now().strftime("%d.%m.%Y %H:%M"))
            )
            conn.commit()
            conn.close()
            
            user_states[user_id] = UserState.MAIN_MENU
            context.user_data.clear()
            
            await update.message.reply_text(
                f"✅ <b>Отлично!</b>\n\n🎯 Цель добавлена!\n📌 {goal_text}",
                parse_mode='HTML',
                reply_markup=InlineKeyboardMarkup([
                    [InlineKeyboardButton("🎯 К целям", callback_data="goals")],
                    [InlineKeyboardButton("🏠 Главное меню", callback_data="back_to_menu")]
                ])
            )
            
        except ValueError:
            await update.message.reply_text("❌ Неверный формат даты! Используйте ДД.ММ.ГГГГ или 'нет'")
        except Exception as e:
            await update.message.reply_text("❌ Ошибка добавления цели")
    
    elif current_state == UserState.ADD_NOTE_TITLE:
        context.user_data['note_title'] = message_text
        user_states[user_id] = UserState.ADD_NOTE_CONTENT
        await update.message.reply_text("📝 Введите содержание заметки:")
    
    elif current_state == UserState.ADD_NOTE_CONTENT:
        try:
            title = context.user_data['note_title']
            content = message_text
            
            conn = sqlite3.connect('students.db')
            cursor = conn.cursor()
            cursor.execute(
                "INSERT INTO notes (user_id, title, content, created_at) VALUES (?, ?, ?, ?)",
                (user_id, title, content, datetime.datetime.now().strftime("%d.%m.%Y %H:%M"))
            )
            conn.commit()
            conn.close()
            
            user_states[user_id] = UserState.MAIN_MENU
            context.user_data.clear()
            
            await update.message.reply_text(
                f"✅ <b>Отлично!</b>\n\n📒 Заметка добавлена!\n📌 <b>{title}</b>\n📝 {content[:50]}...",
                parse_mode='HTML',
                reply_markup=InlineKeyboardMarkup([
                    [InlineKeyboardButton("✏️ К заметкам", callback_data="notes")],
                    [InlineKeyboardButton("🏠 Главное меню", callback_data="back_to_menu")]
                ])
            )
            
        except Exception as e:
            await update.message.reply_text("❌ Ошибка добавления заметки")
    
    elif current_state == UserState.ASK_QUESTION:
        await save_user_question(update, user_id, user, message_text)
        user_states[user_id] = UserState.MAIN_MENU
    
    else:
        # Если сообщение начинается с команды для чата
        if message_text.startswith('/anon '):
            anonymous_message = message_text[6:]  # Убираем "/anon "
            await send_chat_message(update, context, user_id, user, anonymous_message, is_anonymous=True)
        elif message_text.startswith('/chat'):
            await chat_main_menu(update.callback_query, user_id) if update.callback_query else await update.message.reply_text("Используйте кнопку '💬 Общий чат' в меню")
        else:
            await main_menu(update, context)

async def send_chat_message(update, context, user_id, user, message_text, reply_to=None, is_anonymous=False):
    """Отправка сообщения в чат"""
    try:
        # Определяем теги из сообщения
        tags = []
        for tag_keyword, tag in CHAT_TAGS.items():
            if tag_keyword in message_text.lower():
                tags.append(tag)
        
        # Добавляем автоматические теги на основе содержания
        if any(word in message_text.lower() for word in ['?', 'помоги', 'не понимаю']):
            if '#вопрос' not in tags:
                tags.append('#вопрос')
        
        # Извлекаем смайлик из начала сообщения, если есть
        emoji = ''
        if message_text and message_text[0] in ['📚', '🎓', '📝', '❓', '💡', '🔥', '❤️', '👍', '👋']:
            emoji = message_text[0]
            message_text = message_text[1:].strip()
        
        # Добавляем смайлики автоматически
        for word, emojis in CHAT_EMOJIS.items():
            if word in message_text.lower():
                if not any(e in message_text for e in emojis):
                    message_text = f"{random.choice(emojis)} {message_text}"
        
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        
        # Сохраняем сообщение
        cursor.execute('''
            INSERT INTO chat_messages 
            (user_id, username, full_name, message, tags, reply_to, is_anonymous, created_at) 
            VALUES (?, ?, ?, ?, ?, ?, ?, ?)
        ''', (
            user_id,
            user.username,
            user.full_name,
            message_text,
            json.dumps(tags) if tags else None,
            reply_to,
            is_anonymous,
            datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        ))
        
        # Обновляем статистику пользователя
        cursor.execute('''
            UPDATE chat_participants 
            SET message_count = message_count + 1, last_seen = ?
            WHERE user_id = ?
        ''', (datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S"), user_id))
        
        conn.commit()
        conn.close()
        
        # Формируем ответное сообщение
        reply_text = "✅ <b>Сообщение отправлено в чат!</b>\n\n"
        
        if is_anonymous:
            reply_text += "👤 <b>Анонимно</b>\n"
        else:
            reply_text += f"👤 <b>От:</b> {user.first_name}\n"
        
        if tags:
            reply_text += f"🏷️ <b>Теги:</b> {' '.join(tags)}\n"
        
        reply_text += f"💭 <b>Сообщение:</b>\n{message_text[:200]}"
        if len(message_text) > 200:
            reply_text += "..."
        
        keyboard = [
            [InlineKeyboardButton("👁️ Посмотреть чат", callback_data="chat_view")],
            [InlineKeyboardButton("💬 Еще сообщение", callback_data="chat_send")],
            [InlineKeyboardButton("🔙 Назад", callback_data="chat_main")]
        ]
        
        await update.message.reply_text(
            reply_text,
            parse_mode='HTML',
            reply_markup=InlineKeyboardMarkup(keyboard)
        )
        
    except Exception as e:
        logger.error(f"Ошибка отправки в чат: {e}")
        await update.message.reply_text("❌ Ошибка отправки сообщения в чат")

async def save_user_question(update, user_id, user, message_text):
    """Сохранение вопроса пользователя"""
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute(
            """INSERT INTO user_questions 
            (from_user_id, from_username, from_name, question, created_at) 
            VALUES (?, ?, ?, ?, ?)""",
            (user_id, user.username, user.full_name, message_text, 
             datetime.datetime.now().strftime("%d.%m.%Y %H:%M"))
        )
        question_id = cursor.lastrowid
        conn.commit()
        conn.close()
        
        await update.message.reply_text(
            f"✅ <b>Вопрос отправлен!</b>\n\n"
            f"📬 Ваш вопрос был сохранен и передан создателю бота.\n"
            f"📝 <b>Ваш вопрос:</b>\n{message_text[:200]}...\n\n"
            f"🆔 ID вопроса: {question_id}\n"
            f"👤 Вы получите ответ от {YOUR_USERNAME}",
            parse_mode='HTML',
            reply_markup=InlineKeyboardMarkup([
                [InlineKeyboardButton("💬 К вопросам", callback_data="ask_question")],
                [InlineKeyboardButton("🏠 Главное меню", callback_data="back_to_menu")]
            ])
        )
        
        logger.info(f"Новый вопрос от пользователя {user_id} (@{user.username}): {message_text[:100]}...")
        
    except Exception as e:
        logger.error(f"Ошибка сохранения вопроса: {e}")
        await update.message.reply_text("❌ Ошибка отправки вопроса")

async def start_timer_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("⏱️ <b>Таймер учебы запущен!</b>\n\n📚 25 минут концентрации начались!", parse_mode='HTML')

async def start_break_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("☕ <b>Перерыв!</b>\n\n🎮 5 минут отдыха. Расслабьтесь!", parse_mode='HTML')

async def stop_timer_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("⏹️ <b>Таймер остановлен!</b>\n\n📊 Сеанс учебы завершен.", parse_mode='HTML')

async def view_all_questions(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Команда для просмотра всех вопросов (для создателя)"""
    try:
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute(
            """SELECT * FROM user_questions 
            ORDER BY created_at DESC LIMIT 20""",
        )
        questions = cursor.fetchall()
        conn.close()
        
        if not questions:
            await update.message.reply_text("📭 Нет вопросов от пользователей.")
            return
        
        text = "📬 <b>Вопросы от пользователей:</b>\n\n"
        for q in questions:
            text += f"🆔 <b>Вопрос #{q[0]}</b>\n"
            text += f"👤 От: {q[3]} (@{q[2] if q[2] else 'без username'})\n"
            text += f"🆔 User ID: {q[1]}\n"
            text += f"📝 Вопрос: {q[4][:150]}...\n"
            text += f"📅 {q[5]}\n"
            text += f"📊 Статус: {q[6]}\n"
            text += f"─────────────────────\n\n"
        
        await update.message.reply_text(text, parse_mode='HTML')
        
    except Exception as e:
        logger.error(f"Ошибка загрузки всех вопросов: {e}")
        await update.message.reply_text("❌ Ошибка загрузки вопросов")

def main():
    init_db()
    
    try:
        application = Application.builder().token(BOT_TOKEN).build()
        
        application.add_handler(CommandHandler("start", start))
        application.add_handler(CommandHandler("menu", main_menu))
        
        application.add_handler(CommandHandler("start_timer", start_timer_command))
        application.add_handler(CommandHandler("start_break", start_break_command))
        application.add_handler(CommandHandler("stop_timer", stop_timer_command))
        
        # Команда для просмотра вопросов
        application.add_handler(CommandHandler("view_questions", view_all_questions))
        
        # Обработчики callback-запросов
        application.add_handler(CallbackQueryHandler(button_handler))
        
        # Обработчики для дней недели в расписании
        for day in ["понедельник", "вторник", "среда", "четверг", "пятница", "суббота", "воскресенье"]:
            application.add_handler(CallbackQueryHandler(
                lambda update, context, day=day: handle_schedule_day(update.callback_query, update.callback_query.from_user.id, day),
                pattern=f"^day_{day}$"
            ))
        
        # Обработчики для пропуска полей в расписании
        application.add_handler(CallbackQueryHandler(
            lambda update, context: update.callback_query.edit_message_text(
                "👨‍🏫 <b>Учитель/Преподаватель</b>\n\nВведите имя учителя или преподавателя:",
                parse_mode='HTML'
            ),
            pattern="^skip_room$"
        ))
        
        application.add_handler(CallbackQueryHandler(
            lambda update, context: finish_schedule(update.callback_query, update.callback_query.from_user.id),
            pattern="^skip_teacher$"
        ))
        
        # Обработчики для пагинации чата
        application.add_handler(CallbackQueryHandler(
            lambda update, context: view_chat_messages(update.callback_query, update.callback_query.from_user.id, int(update.callback_query.data.split("_")[2])),
            pattern="^chat_page_"
        ))
        
        # Обработчик для просмотра расписания
        application.add_handler(CallbackQueryHandler(
            lambda update, context: view_schedule(update.callback_query, update.callback_query.from_user.id),
            pattern="^view_schedule$"
        ))
        
        # Основной обработчик сообщений
        application.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_message))
        
        print("🤖 Бот запущен!")
        print(f"💬 Функция личных вопросов активирована для {YOUR_USERNAME}")
        print("📅 Пользователи теперь могут создавать своё расписание!")
        print("💬 Общий чат активирован с тегами и смайликами!")
        application.run_polling()
        
    except Exception as e:
        logger.error(f"Ошибка запуска: {e}")

async def finish_schedule(query, user_id):
    """Завершение добавления расписания с сохранением в БД"""
    try:
        # Получаем данные из контекста
        context = query.message.chat
        
        day = context.user_data.get('schedule_day')
        subject = context.user_data.get('schedule_subject')
        time = context.user_data.get('schedule_time')
        room = context.user_data.get('schedule_room')
        
        # Определяем эмодзи из предмета
        emoji = ''
        if subject and subject[0] in ['📚', '🎓', '📝', '🧪', '🔬', '📐', '🌍', '🌐', '📖', '⚽', '🎨', '🎵']:
            emoji = subject[0]
            subject = subject[1:].strip()
        
        conn = sqlite3.connect('students.db')
        cursor = conn.cursor()
        cursor.execute('''
            INSERT INTO schedule 
            (user_id, day_of_week, subject, time, room, emoji) 
            VALUES (?, ?, ?, ?, ?, ?)
        ''', (user_id, day, subject, time, room, emoji))
        
        conn.commit()
        conn.close()
        
        # Очищаем данные
        context.user_data.clear()
        user_states[user_id] = UserState.MAIN_MENU
        
        await query.edit_message_text(
            f"✅ <b>Урок добавлен в расписание!</b>\n\n"
            f"📅 <b>{day.capitalize()}</b>\n"
            f"{emoji} <b>{subject}</b>\n"
            f"🕒 <b>{time}</b>\n"
            f"🏫 {room if room else 'Аудитория не указана'}\n\n"
            f"✨ Урок успешно сохранен в ваше расписание!",
            parse_mode='HTML',
            reply_markup=InlineKeyboardMarkup([
                [InlineKeyboardButton("➕ Добавить еще урок", callback_data="add_schedule")],
                [InlineKeyboardButton("👁️ Посмотреть расписание", callback_data="view_schedule")],
                [InlineKeyboardButton("🔙 Назад", callback_data="back_to_menu")]
            ])
        )
        
    except Exception as e:
        logger.error(f"Ошибка сохранения расписания: {e}")
        await query.edit_message_text("❌ Ошибка сохранения урока в расписание")

if __name__ == "__main__":
    main()
