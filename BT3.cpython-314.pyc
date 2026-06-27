from fastapi import FastAPI

app = FastAPI()

students = [
    {"id": 1, "name": "An", "status": "active"},
    {"id": 2, "name": "Binh", "status": "inactive"},
    {"id": 3, "name": "Cuong", "status": "active"},
    {"id": 4, "name": "Dung", "status": "pending"}
]

@app.get("/students/active")
def get_students():
    active_students = []
    for s in students:
        if s["status"] == "active":
            active_students.append(s)

    if not active_students:
        return {
            "message": "Không có sinh viên đang học",
            "data": []
        }

    return  {
    "message": "Danh sách sinh viên đang học",
    "data": active_students
}