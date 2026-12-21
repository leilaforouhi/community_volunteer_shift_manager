import json
from pathlib import Path
from datetime import datetime

DATA_FILE = Path("volunteer_data.json")


def load_data():
    if not DATA_FILE.exists():
        return {"volunteers": [], "shifts": []}

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))

        if not isinstance(data, dict):
            raise ValueError("Invalid data structure")

        volunteers = data.get("volunteers", [])
        shifts = data.get("shifts", [])

        return {
            "volunteers": volunteers if isinstance(volunteers, list) else [],
            "shifts": shifts if isinstance(shifts, list) else []
        }

    except (json.JSONDecodeError, OSError, ValueError):
        print("Warning: Could not load volunteer records.")
        return {"volunteers": [], "shifts": []}


def save_data(data):
    DATA_FILE.write_text(
        json.dumps(data, indent=4),
        encoding="utf-8"
    )


def next_id(items):
    return max(
        (
            item.get("id", 0)
            for item in items
            if isinstance(item, dict)
            and isinstance(item.get("id"), int)
        ),
        default=0
    ) + 1


def add_volunteer(data):
    name = input("Volunteer name: ").strip()
    email = input("Email address: ").strip()
    phone = input("Phone number: ").strip()

    if not name or not email or not phone:
        print("All volunteer details are required.")
        return

    if "@" not in email or "." not in email.split("@")[-1]:
        print("Please enter a valid email address.")
        return

    if any(
        item.get("email", "").lower() == email.lower()
        for item in data["volunteers"]
    ):
        print("A volunteer with this email already exists.")
        return

    volunteer = {
        "id": next_id(data["volunteers"]),
        "name": name,
        "email": email,
        "phone": phone,
        "registered_at": datetime.now().strftime("%Y-%m-%d")
    }

    data["volunteers"].append(volunteer)
    save_data(data)

    print(f"Volunteer registered. ID: {volunteer['id']}")


def create_shift(data):
    title = input("Activity title: ").strip()
    location = input("Activity location: ").strip()
    shift_date = input("Date (YYYY-MM-DD): ").strip()
    start_time = input("Start time (HH:MM): ").strip()

    if not all([title, location, shift_date, start_time]):
        print("All shift details are required.")
        return

    try:
        scheduled_date = datetime.strptime(shift_date, "%Y-%m-%d")
        datetime.strptime(start_time, "%H:%M")

        capacity = int(input("Maximum volunteer capacity: "))

        if capacity < 1:
            print("Capacity must be at least one.")
            return

    except ValueError:
        print("Invalid date, time, or capacity.")
        return

    shift = {
        "id": next_id(data["shifts"]),
        "title": title,
        "location": location,
        "date": scheduled_date.strftime("%Y-%m-%d"),
        "start_time": start_time,
        "capacity": capacity,
        "assignments": []
    }

    data["shifts"].append(shift)
    save_data(data)

    print(f"Shift created successfully. ID: {shift['id']}")


def assign_volunteer(data):
    try:
        shift_id = int(input("Enter shift ID: "))
        volunteer_id = int(input("Enter volunteer ID: "))
    except ValueError:
        print("Please enter valid numeric IDs.")
        return

    shift = next(
        (
            item for item in data["shifts"]
            if item.get("id") == shift_id
        ),
        None
    )

    volunteer = next(
        (
            item for item in data["volunteers"]
            if item.get("id") == volunteer_id
        ),
        None
    )

    if not shift:
        print("Shift not found.")
        return

    if not volunteer:
        print("Volunteer not found.")
        return

    assignments = shift.setdefault("assignments", [])

    if volunteer_id in assignments:
        print("This volunteer is already assigned.")
        return

    if len(assignments) >= shift.get("capacity", 0):
        print("This shift has reached its maximum capacity.")
        return

    assignments.append(volunteer_id)
    save_data(data)

    print(
        f"{volunteer['name']} assigned to "
        f"{shift['title']} successfully."
    )


def mark_attendance(data):
    try:
        shift_id = int(input("Enter shift ID: "))
        volunteer_id = int(input("Enter volunteer ID: "))
    except ValueError:
        print("Please enter valid numeric IDs.")
        return

    shift = next(
        (
            item for item in data["shifts"]
            if item.get("id") == shift_id
        ),
        None
    )

    if not shift:
        print("Shift not found.")
        return

    if volunteer_id not in shift.get("assignments", []):
        print("This volunteer is not assigned to the shift.")
        return

    attendance = shift.setdefault("attendance", {})

    print("1. Present")
    print("2. Absent")

    choice = input("Select attendance status: ").strip()

    if choice == "1":
        attendance[str(volunteer_id)] = "present"
    elif choice == "2":
        attendance[str(volunteer_id)] = "absent"
    else:
        print("Invalid attendance option.")
        return

    save_data(data)
    print("Attendance recorded successfully.")


def show_volunteers(data):
    if not data["volunteers"]:
        print("No volunteers registered.")
        return

    print("\nREGISTERED VOLUNTEERS")

    for volunteer in data["volunteers"]:
        print(
            f"ID: {volunteer.get('id')} | "
            f"Name: {volunteer.get('name')} | "
            f"Email: {volunteer.get('email')} | "
            f"Phone: {volunteer.get('phone')}"
        )


def show_shifts(data):
    if not data["shifts"]:
        print("No volunteer shifts created.")
        return

    print("\nCOMMUNITY VOLUNTEER SHIFTS")

    for shift in data["shifts"]:
        assignments = shift.get("assignments", [])

        print("-" * 45)
        print(f"ID: {shift.get('id')}")
        print(f"Activity: {shift.get('title')}")
        print(f"Location: {shift.get('location')}")
        print(f"Date: {shift.get('date')}")
        print(f"Start time: {shift.get('start_time')}")
        print(
            f"Capacity: {len(assignments)}/"
            f"{shift.get('capacity', 0)}"
        )


def attendance_report(data):
    if not data["shifts"]:
        print("No shift data available.")
        return

    print("\nVOLUNTEER ATTENDANCE REPORT")

    for shift in data["shifts"]:
        attendance = shift.get("attendance", {})
        assignments = shift.get("assignments", [])

        present = sum(
            1 for volunteer_id in assignments
            if attendance.get(str(volunteer_id)) == "present"
        )

        absent = sum(
            1 for volunteer_id in assignments
            if attendance.get(str(volunteer_id)) == "absent"
        )

        print(
            f"{shift.get('title')} | "
            f"Assigned: {len(assignments)} | "
            f"Present: {present} | "
            f"Absent: {absent} | "
            f"Not recorded: {len(assignments) - present - absent}"
        )


def main():
    data = load_data()

    while True:
        print("\nCOMMUNITY VOLUNTEER SHIFT MANAGER")
        print("1. Register volunteer")
        print("2. Create activity shift")
        print("3. Assign volunteer to shift")
        print("4. Record attendance")
        print("5. View volunteers")
        print("6. View scheduled shifts")
        print("7. Generate attendance report")
        print("8. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_volunteer(data)
        elif choice == "2":
            create_shift(data)
        elif choice == "3":
            assign_volunteer(data)
        elif choice == "4":
            mark_attendance(data)
        elif choice == "5":
            show_volunteers(data)
        elif choice == "6":
            show_shifts(data)
        elif choice == "7":
            attendance_report(data)
        elif choice == "8":
            print("Volunteer manager closed.")
            break
        else:
            print("Invalid option. Please try again.")


if __name__ == "__main__":
    main()
