1. Lấy toàn bộ danh sách công việc, người dùng.
	GET /api/v1/tasks : Lấy về toàn bộ danh sách công việc
	GET /api/v1/users : Lấy về toàn bộ danh sách người dùng
2. Tạo mới công việc, tạo mới người dùng.
	POST /api/v1/tasks : Tạo mới một công việc
	POST /api/v1/users : Tạo mới người dùng
3. Cập nhật trạng thái một công việc, cập nhật vai trò của người dùng.
	PUT /api/v1/tasks/{id}/status : Cập nhật trạng thái một công việc
	PUT /api/v1/users/{id}/role : Cập nhật vai trò của người dùng
4. Xóa một công việc, xóa một người dùng khỏi hệ thống.
	DELETE /api/v1/tasks/{id} : Xóa một công việc khỏi hệ thống
	DELETE /api/v1/users/{id} : Xóa một người dùng khỏi hệ thống
5. Tìm các công việc có mức độ ưu tiên là "high".
	GET /api/v1/tasks?priority=high
6. Tìm các công việc có độ ưu tiên là "high" và được giao cho người dùng với id là 1.
	GET /api/v1/tasks?priority=high&userId=1
7. Liệt kê toàn bộ công việc của 1 người dùng.
	GET /api/v1/users/{userId}/tasks
8. Gắn công việc cho người dùng.
	PUT /api/v1/tasks/{taskId}/users/{userId}