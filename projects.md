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
public class TaskAdapter extends RecyclerView.Adapter<TaskAdapter.TaskViewHolder> {
    private List<Task> taskList;

    public TaskAdapter(List<Task> taskList) {
        this.taskList = taskList;
    }

    @Override
    public TaskViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext()).inflate(R.layout.task_item, parent, false);
        return new TaskViewHolder(view);
    }

    @Override
    public void onBindViewHolder(TaskViewHolder holder, int position) {
        Task task = taskList.get(position);
        holder.taskName.setText(task.getName());
        holder.dueDate.setText(task.getDueDate());
    }

    @Override
    public int getItemCount() {
        return taskList.size();
    }

    public static class TaskViewHolder extends RecyclerView.ViewHolder {
        TextView taskName, dueDate;

        public TaskViewHolder(View itemView) {
            super(itemView);
            taskName = itemView.findViewById(R.id.task_name);
            dueDate = itemView.findViewById(R.id.task_due_date);
        }
    }
}
public class ReminderReceiver extends BroadcastReceiver {
    @Override
    public void onReceive(Context context, Intent intent) {
        String taskName = intent.getStringExtra("taskName");

        NotificationCompat.Builder builder = new NotificationCompat.Builder(context, "SmartToDoChannel")
            .setSmallIcon(R.drawable.ic_notification)
            .setContentTitle("마감일 알림")
            .setContentText(taskName + " 작업의 마감일입니다.")
            .setPriority(NotificationCompat.PRIORITY_HIGH);

        NotificationManagerCompat notificationManager = NotificationManagerCompat.from(context);
        notificationManager.notify(1, builder.build());
    }
}
