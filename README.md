# plapeoney.learn
# plapeoney.learn
class Task:
    def __init__(self, title, date, time, category, priority, status="pending"):
        self.title = title
        self.date = date       # yyyy-mm-dd
        self.time = time       # HH:MM
        self.category = category
        self.priority = priority
        self.status = status
tasks = []

def add_task():
    title = input("ชื่องาน: ")
    date = input("วันที่ (yyyy-mm-dd): ")
    time = input("เวลา (HH:MM): ")
    category = input("หมวดหมู่: ")
    priority = input("ความสำคัญ (Low/Medium/High): ")

    task = {
        "title": title,
        "date": date,
        "time": time,
        "category": category,
        "priority": priority,
        "status": "pending"
    }
    tasks.append(task)
    print("เพิ่มงานเรียบร้อย!\n")

def show_tasks():
    print("\n--- ตารางงานทั้งหมด ---")
    for i, t in enumerate(tasks):
        print(f"{i+1}. {t['date']} {t['time']} | {t['title']} [{t['priority']}]")
    print("-------------------------\n")

while True:
    print("1. เพิ่มงาน")
    print("2. ดูตารางงาน")
    print("3. ออก")
    choice = input("เลือกเมนู: ")

    if choice == "1":
        add_task()
    elif choice == "2":
        show_tasks()
    elif choice == "3":
        break
