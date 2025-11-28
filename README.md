Python 3.9.13 (v3.9.13:6de2ca5339, May 17 2022, 11:23:25) 
[Clang 6.0 (clang-600.0.57)] on darwin
Type "help", "copyright", "credits" or "license()" for more information.
>>> import smtplib
from email.mime.text import MIMEText
from telegram import Update
from telegram.ext import (
    Application, CommandHandler, MessageHandler,
    ContextTypes, filters, ConversationHandler
)

# --- Настройки ---
EMAIL_FROM = "order@formatcase.ru"
EMAIL_PASSWORD = "V2asilan9087493"
SMTP_SERVER = "mail.hosting.reg.ru"
SMTP_PORT = 465
EMAIL_FROM = "order@formatcase.ru"   # должна быть реальной почтой с доступом к SMTP
EMAIL_PASSWORD = "V2asilan9087493"  # для Yandex — пароль приложения!

# Стадии диалога
PHONE_MODEL, FULL_NAME, PHONE_NUMBER, EMAIL = range(4)

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Здравствуйте! Добро пожаловать в FormatCase.\n\nПожалуйста, укажите модель вашего телефона (например, iPhone 15, Samsung Galaxy A54):")
    return PHONE_MODEL

async def phone_model(update: Update, context: ContextTypes.DEFAULT_TYPE):
    context.user_data['phone_model'] = update.message.text
    await update.message.reply_text("Укажите, пожалуйста, вашу фамилию и имя:")
    return FULL_NAME

async def full_name(update: Update, context: ContextTypes.DEFAULT_TYPE):
    context.user_data['full_name'] = update.message.text
    await update.message.reply_text("Введите ваш номер телефона:")
    return PHONE_NUMBER

async def phone_number(update: Update, context: ContextTypes.DEFAULT_TYPE):
    context.user_data['phone'] = update.message.text
    await update.message.reply_text("Введите ваш email:")
    return EMAIL

async def email(update: Update, context: ContextTypes.DEFAULT_TYPE):
    context.user_data['email'] = update.message.text

    # Формируем сообщение
    msg_text = f"""📨 Новый заказ на чехол!

📱 Модель телефона: {context.user_data['phone_model']}
👤 ФИО: {context.user_data['full_name']}
📞 Телефон: {context.user_data['phone']}
✉️ Email: {context.user_data['email']}

— Отправлено через Telegram-бота FormatCase
"""

    # Отправка email
    try:
        msg = MIMEText(msg_text, 'plain', 'utf-8')
        msg['Subject'] = "Новый заказ — FormatCase"
        msg['From'] = EMAIL_FROM
        msg['To'] = EMAIL_TO

        with smtplib.SMTP_SSL(SMTP_SERVER, SMTP_PORT) as server:
            server.login(EMAIL_FROM, EMAIL_PASSWORD)
            server.sendmail(EMAIL_FROM, EMAIL_TO, msg.as_string())

        await update.message.reply_text("✅ Спасибо! Ваш заказ принят. Мы свяжемся с вами в ближайшее время.")
    except Exception as e:
        print("Ошибка отправки email:", e)
        await update.message.reply_text("❗ Произошла ошибка при отправке. Пожалуйста, напишите нам напрямую: order@formatcase.ru")

    return ConversationHandler.END

async def cancel(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Заказ отменён.")
    return ConversationHandler.END

def main():
    app = Application.builder().token(BOT_TOKEN).build()

    conv_handler = ConversationHandler(
        entry_points=[CommandHandler("start", start)],
        states={
            PHONE_MODEL: [MessageHandler(filters.TEXT & ~filters.COMMAND, phone_model)],
            FULL_NAME: [MessageHandler(filters.TEXT & ~filters.COMMAND, full_name)],
            PHONE_NUMBER: [MessageHandler(filters.TEXT & ~filters.COMMAND, phone_number)],
            EMAIL: [MessageHandler(filters.TEXT & ~filters.COMMAND, email)],
        },
        fallbacks=[CommandHandler("cancel", cancel)]
    )

    app.add_handler(conv_handler)
    print("Бот запущен...")
    app.run_polling()

if __name__ == "__main__":
    main()
