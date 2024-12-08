DatabaseReference databaseReference = FirebaseDatabase.getInstance().getReference("tasks");

public void addTask(String taskId, String taskName, String dueDate) {
    Map<String, Object> taskData = new HashMap<>();
    taskData.put("name", taskName);
    taskData.put("dueDate", dueDate);

    databaseReference.child(taskId).setValue(taskData)
        .addOnSuccessListener(aVoid -> {
            Log.d("SmartToDo", "Task added successfully");
        })
        .addOnFailureListener(e -> {
            Log.e("SmartToDo", "Failed to add task", e);
        });
}
