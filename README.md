# swiggy-data-analysis-python
Повний Цикл Аналізу Даних на Python
# 📊 Аналіз Продажів Swiggy

Аналіз датасету замовлень їжі з платформи Swiggy: ресторани, страви, ціни, рейтинги та географія продажів по Індії.

## 📁 Дані

Файл `[swiggy_data.xlsx](https://github.com/user-attachments/files/31351697/swiggy_data.xlsx)
` містить 197 430 рядків та 10 колонок:

| Колонка | Опис |
|---|---|
| State | Штат |
| City | Місто |
| Order Date | Дата замовлення |
| Restaurant Name | Назва ресторану |
| Location | Район/локація ресторану |
| Category | Категорія страви |
| Dish Name | Назва страви |
| Price (INR) | Ціна в рупіях |
| Rating | Рейтинг страви/ресторану |
| Rating Count | Кількість оцінок |

## 🧭 Структура аналізу

### 1. Імпорт бібліотек
Підключення `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly` — інструментів для роботи з таблицями та побудови графіків.

### 2. Перевірка даних
Огляд датасету: перші/останні рядки, розмір таблиці, типи колонок, наявність пропусків. Перший крок будь-якого аналізу — переконатись, що дані коректні.

### 3. KPI (ключові показники)
Базові підсумкові цифри по всьому датасету: загальна сума продажів, середній рейтинг, середній чек, загальна кількість оцінок і замовлень.

### 4. Продуктова аналітика
Розбивка показників по містах: середній рейтинг, дохід, середній чек, кількість замовлень — щоб знайти найприбутковіші й найякісніші за обслуговуванням регіони.

### 5. Категоріальний аналіз
Створення нових ознак: поділ страв на дорогі/дешеві за ціною, поділ ресторанів на "дуже добрі"/"нормальні"/"погані" за рейтингом — для подальшого групування.

### 6. Просунута аналітика
- Порівняння виручки день-до-дня (зростання/спад)
- Ранжування ресторанів за рейтингом
- Кумулятивна сума доходу за місяць
- Ковзне середнє рейтингу (3 дні) для згладжування трендів

### 7. Графіки
Візуалізація: розподіл цін, дохід по штатах, залежність ціни від кількості оцінок, топ-10 міст за доходом, частка доходу по категоріях, розподіл рейтингів.

## ▶️ Можете перейти та переглянути Код та Графіки

https://colab.research.google.com/drive/1CvqMrxDS2yIIZgovvLoTZnZbpAiIIulv?usp=sharing

## 💻 Код

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px

# === Перевірка Даних ===
df = pd.read_excel('swiggy_data.xlsx')

df.head(10)
df.tail()

print('Кількість рядків:', df.shape[0])
print('Кількість стовпців:', df.shape[1])

df.info()
df.dtypes

df['Order Date'] = pd.to_datetime(df['Order Date'])  ##Приведення до типу дати

df.describe()

# === KPI's ===

##Загальний обсяг продажів
total_sales = df['Price (INR)'].sum().round(2)
print("Загальна Вартість Продажів:", total_sales)

##Середній рейтинг
average_rating = df['Rating'].mean().round(2)
print('Середній рейтинг:', average_rating)

##Середня вартість замовлення
average_price = df["Price (INR)"].mean().round(2)
print('Середня вартість замовлення:', average_price)

##Кількість оцінок
ratings_count = df['Rating Count'].sum()
print("Кількість оцінок:", ratings_count)

##Загальна кількість замовлень
total_orders = df['Order Date'].count()
print("Загальна кість замовлень:", total_orders)

# === Блок Продуктової Аналітики ===

##Середній рейтинг по всіх ресторанах за спаданням
df.groupby('City')['Rating'].mean().sort_values(ascending=False)

##Для кожного міста по його доходу проводимо аналітичні операції
df.groupby('City')['Price (INR)'].agg(['sum', 'mean', 'median', 'min', 'max'])

##Для кожного міста порахували total_sales - загальну виручку,
##avg_sum - середню суму виручки, count_of_orders - кількість клієнтів
df.groupby('City').agg(
    total_sales=('Price (INR)', 'sum'),
    avg_sum=('Price (INR)', 'mean'),
    count_of_orders=('Order Date', 'count')
)

# === Категоріальний Аналіз ===

##Додамо колонку: якщо прайс більший за 100 - Big price, якщо менше - Small price
df['category_price'] = np.where(df['Price (INR)'] > 100, 'Big price', 'Smal price')

##Середні продажі за квітень з розбивкою на Big та Small
april_df = df.query("'2025-03-01' < `Order Date` < '2025-03-31'").groupby("City")["Price (INR)"].mean()
april_df = pd.DataFrame(april_df)  ##Перетворюємо Series назад в DataFrame
april_df['category'] = np.where(april_df['Price (INR)'] > 275, "Big", "Small")

##Категорії по рейтингам ресторанів
def catrgory_restoran_rating(x):
    if pd.isna(x):
        return None
    elif x >= 4.5:
        return "Verry good"
    elif x >= 3.8:
        return "Normal"
    else:
        return "Bad"

df['category_restorsn_rating'] = df['Rating'].apply(catrgory_restoran_rating)

# === Використання Просунутих Аналітичних Функцій ===

##Виручка за квітень по днях, порівняння з попереднім днем (плюс/мінус)
april_of_price = (
    df[(df["Order Date"] >= "2025-04-01") & (df["Order Date"] <= "2025-04-30")]
    .groupby("Order Date")["Price (INR)"]
    .sum()
    .sort_index(ascending=True)
)
april_of_price = pd.DataFrame(april_of_price)
april_of_price["Sum_Price_1_Day_ago"] = april_of_price["Price (INR)"].shift()
april_of_price["Diff_Price_with_Price_1_Ago"] = april_of_price["Price (INR)"] - april_of_price["Sum_Price_1_Day_ago"]
april_of_price["Categories"] = np.where(
    april_of_price["Diff_Price_with_Price_1_Ago"] > 0, "In the plus", "In the minuse"
)

##Ранжування оцінок
df["Rating_rank"] = df["Rating"].rank(ascending=False, method="min")
df.sort_values("Rating_rank", ascending=True)

##Кумулятивна сума доходу за березень
data_mart = df.query("'2025-03-01' <= `Order Date` <= '2025-03-31'")[['Order Date', 'Price (INR)']]
data_group_marth = data_mart.groupby('Order Date')['Price (INR)'].sum().reset_index().sort_values("Order Date", ascending=True)
data_group_marth['cumsum'] = data_group_marth['Price (INR)'].cumsum()

##Ковзне середнє рейтингу за 3 дні
daily_rating = (
    df.groupby("Order Date")["Rating"]
    .mean()
    .reset_index()
    .sort_values("Order Date", ascending=True)
)
daily_rating["Rating_Rolling_3_Days"] = daily_rating["Rating"].rolling(window=3).mean()

# === Побудова графіків ===

##Розподіл цін
sns.histplot(df['Price (INR)'], kde=True, bins=30)

##Дохід по штатах
state_profit = df.groupby('State')['Price (INR)'].sum()
plt.plot(state_profit)
plt.xticks(rotation=45, ha='right')

##Залежність ціни від кількості оцінок
plt.scatter(df['Price (INR)'], df['Rating Count'], color="skyblue", alpha=0.3, label='Страви')
plt.title('Залежність ціни від кількості оцінок')
plt.xlabel('Ціна')
plt.ylabel('Кількість оцінок')
plt.legend()
plt.show()

##3D графік: ціна, кількість оцінок, рейтинг
X = df['Price (INR)']
Y = df['Rating Count']
Z = df['Rating']
fig = plt.figure()
ax = fig.add_subplot(111, projection='3d')
ax.scatter(X, Y, Z, c='red', marker='o', label="Дані")

##Кількість замовлень і середня ціна в часі
data = df.groupby('Order Date')['Order Date'].count()
data1 = df.groupby('Order Date')['Price (INR)'].mean()
plt.plot(data, label="Кількість замовлень")
plt.plot(data1, label="Середня ціна замовлення")
plt.xticks(rotation=45, ha='right')
plt.legend()
plt.xlabel('Період')
plt.ylabel('Кількість замовлень')

##Топ-10 міст за доходом
data2 = df.groupby('City')['Price (INR)'].sum().reset_index().sort_values(['Price (INR)'], ascending=False).head(10)
plt.bar(data2['City'], data2['Price (INR)'])
plt.xticks(rotation=45, ha='right')
plt.title('Топ 10 міст за доходом')
plt.xlabel('Міста')
plt.ylabel('Сума доходу в млн')

##Розподіл цін до 1500 INR
plt.hist(
    df[df["Price (INR)"] <= 1500]["Price (INR)"],
    bins=30, color="blue", edgecolor="black", alpha=0.7,
)
plt.title("Розподіл цін (до 1500 INR)")
plt.xlabel("Ціна (INR)")
plt.ylabel("Кількість страв")
plt.show()

##Частка доходу по категоріях (топ-5)
data3 = df.groupby('Category')['Price (INR)'].sum().reset_index().sort_values('Price (INR)', ascending=False).head(5)
x = data3['Category']
y = data3['Price (INR)']
colors = ['Lightcoral', 'Lightblue', 'Lightgreen', 'Lightyellow', 'red']
plt.pie(y, labels=x, colors=colors, autopct="%1.1f%%")
plt.show()

##Розподіл рейтингів по категоріях
sns.histplot(x='Rating', hue='category_restorsn_rating', data=df, kde=True)

##Зв'язок ціни та рейтингу
sns.scatterplot(
    x='Price (INR)', y='Rating',
    hue='category_restorsn_rating', size='Rating',
    data=df, palette='Set2'
)
```

## 📌 Технології

`Python` · `pandas` · `numpy` · `matplotlib` · `seaborn` · `plotly`

## 🔎 Висновки та рекомендації

> Нижче — інтерпретація результатів аналізу з точки зору бізнесу. Конкретні цифри (позначені `[...]`) підстав зі свого виводу коду — тут наведена логіка, за якою їх варто читати й що з ними робити команді.

### KPI — загальна картина
Загальний дохід, середній чек (`[average_price]` INR) і середній рейтинг (`[average_rating]`) дають базову точку відліку. Якщо середній рейтинг вищий за 4.3–4.5 — сервіс сприймається добре, є простір радше масштабувати, ніж "гасити пожежі" з якістю.

**Рекомендація:** відстежувати ці KPI помісячно як дашборд, а не одноразово — щоб бачити тренд, а не знімок.

### Географія (міста/штати)
Групування по `City` показує, які міста дають найбільший дохід і де найвищий середній рейтинг. Часто є розрив: місто з високим доходом не завжди має найкращий рейтинг — і навпаки.

**Рекомендація:**
- Топ-міста за доходом (графік "Топ 10 міст") — пріоритет для утримання партнерів-ресторанів і масштабування промо-бюджету.
- Міста з високим доходом, але низьким рейтингом — сигнал перевірити якість сервісу/доставки локально, перш ніж туди вкладати більше маркетингу.
- Міста з високим рейтингом, але низьким доходом — потенціал для росту через рекламу чи розширення асортименту ресторанів.

### Ціна vs популярність (scatter plot)
Графік залежності ціни від кількості оцінок показує, чи дорожчі страви отримують менше замовлень. Якщо кластер оцінок концентрується в нижньому ціновому сегменті — аудиторія ціночутлива.

**Рекомендація:** якщо дорогі страви явно недоотримують оцінок відносно дешевих — переглянути позиціонування преміум-сегменту (акції, комбо, підкреслення цінності) замість простого зниження ціни.

### Категорії страв (кругова діаграма)
Топ-5 категорій за доходом показують, на чому тримається виручка платформи.

**Рекомендація:**
- Категорії-лідери — пріоритет для утримання постачальників і швидкості доставки саме по них.
- Категорії поза топ-5 з хорошим рейтингом, але низьким доходом — кандидати на просування (можуть бути недооцінені користувачами через погану видимість, а не погану якість).

### Рейтинг ресторанів (Very good / Normal / Bad)
Розподіл ресторанів по категоріях рейтингу (`category_restorsn_rating`) показує, яка частка партнерів "проблемна".

**Рекомендація:** ресторани в категорії "Bad" — список для проактивного зв'язку служби якості: з'ясувати причину (час доставки, температура їжі, точність замовлення) до того, як вони почнуть впливати на репутацію платформи в цілому.

### Динаміка день-до-дня та кумулятивний дохід
Порівняння виручки з попереднім днем ("In the plus" / "In the minuse") і кумулятивна сума за місяць показують, чи ріст стабільний чи стрибкоподібний (наприклад, через акції/вихідні).

**Рекомендація:** зіставити дні з різким падінням доходу з зовнішніми факторами (свята, погода, збої додатку) — якщо падіння системне (кожні вихідні) — це привід переглянути графік акцій під вихідні дні.

### Ковзне середнє рейтингу (3 дні)
Згладжений тренд рейтингу показує, чи якість сервісу стабільна, чи є деградація в часі, приховані одноденними викидами.

**Рекомендація:** якщо тренд ковзного середнього повільно спадає протягом кількох тижнів — це раніший сигнал проблеми з якістю, ніж окремі низькі оцінки, і варто реагувати саме на тренд, а не на поодинокі відгуки.

---

**Наступні кроки для команди:**
1. Автоматизувати цей аналіз у щомісячний дашборд (наприклад, через `plotly`/`streamlit` або BI-інструмент).
2. Додати сегментацію по часу доби / дню тижня — зараз аналіз бачить дні, але не патерни всередині доби.
3. Зв'язати рейтинг з причинами (коментарі клієнтів, якщо є) для якісного, а не тільки кількісного розуміння проблемних ресторанів.
