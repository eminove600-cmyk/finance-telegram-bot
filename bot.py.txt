import telebot
from telebot import types

TOKEN = "8679871138:AAGGhjBMG-T4Qe__HxfeFKVVrzorDGC5dS4"

bot = telebot.TeleBot(TOKEN)

@bot.message_handler(commands=['start'])
def start(message):
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    
    btn1 = types.KeyboardButton("📚 Что такое финансовая грамотность")
    btn2 = types.KeyboardButton("💰 Как управлять деньгами")
    btn3 = types.KeyboardButton("🏦 Банковская карта")
    btn4 = types.KeyboardButton("📈 Как копить деньги")
    btn5 = types.KeyboardButton("❓ Вопрос")

    markup.add(btn1, btn2, btn3, btn4, btn5)

    bot.send_message(
        message.chat.id,
        "Привет! 👋\n\nЯ бот-консультант по финансовой грамотности для подростков.\nВыбери тему:",
        reply_markup=markup
    )

@bot.message_handler(content_types=['text'])
def answer(message):

    if message.text == "📚 Что такое финансовая грамотность":
        bot.send_message(
            message.chat.id,
            "Финансовая грамотность — это умение правильно управлять своими деньгами:\n\n"
            "• планировать расходы\n"
            "• копить деньги\n"
            "• не тратить всё сразу\n"
            "• принимать разумные финансовые решения"
        )

    elif message.text == "💰 Как управлять деньгами":
        bot.send_message(
            message.chat.id,
            "Советы по управлению карманными деньгами:\n\n"
            "1️⃣ Планируй расходы\n"
            "2️⃣ Не трать всё сразу\n"
            "3️⃣ Откладывай хотя бы 10%\n"
            "4️⃣ Избегай импульсивных покупок"
        )

    elif message.text == "🏦 Банковская карта":
        bot.send_message(
            message.chat.id,
            "Банковская карта — это инструмент для хранения и использования денег.\n\n"
            "С её помощью можно:\n"
            "• оплачивать покупки\n"
            "• переводить деньги\n"
            "• хранить деньги безопасно\n\n"
            "⚠️ Никогда не сообщай PIN-код и данные карты."
        )

    elif message.text == "📈 Как копить деньги":
        bot.send_message(
            message.chat.id,
            "Как начать копить деньги:\n\n"
            "• поставь цель\n"
            "• откладывай часть денег\n"
            "• не трать накопления без необходимости\n"
            "• веди учёт доходов и расходов"
        )

    elif message.text == "❓ Вопрос":
        bot.send_message(
            message.chat.id,
            "Если у тебя есть вопрос о деньгах, напиши его. "
            "Я постараюсь помочь!"
        )

    else:
        bot.send_message(
            message.chat.id,
            "Я пока не знаю ответ на этот вопрос, но советую изучить разделы меню 📚"
        )

bot.polling()