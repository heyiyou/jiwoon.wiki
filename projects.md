import android.app.AlarmManager;
import android.app.PendingIntent;
import android.content.Context;
import android.content.Intent;
import android.os.Bundle;
import android.util.Log;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;
import androidx.recyclerview.widget.LinearLayoutManager;
import androidx.recyclerview.widget.RecyclerView;

import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;

import java.util.HashMap;
import java.util.Map;

public class MainActivity extends AppCompatActivity {
    private DatabaseReference databaseReference;
    private RecyclerView recyclerView;
    private TaskAdapter taskAdapter;
    private Button addTaskButton;
    private EditText taskNameInput, taskDueDateInput;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Firebaseの初期化
        databaseReference = FirebaseDatabase.getInstance().getReference("tasks");

        // UI要素の初期化
        recyclerView = findViewById(R.id.recycler_view);
        recyclerView.setLayoutManager(new LinearLayoutManager(this));
        taskAdapter = new TaskAdapter();
        recyclerView.setAdapter(taskAdapter);

        taskNameInput = findViewById(R.id.task_name_input);
        taskDueDateInput = findViewById(R.id.task_due_date_input);
        addTaskButton = findViewById(R.id.add_task_button);

        // ボタンのクリックリスナー
        addTaskButton.setOnClickListener(v -> {
            String taskName = taskNameInput.getText().toString();
            String dueDate = taskDueDateInput.getText().toString();

            if (!taskName.isEmpty() && !dueDate.isEmpty()) {
                addTaskToDatabase(taskName, dueDate);
                setReminder(taskName, System.currentTimeMillis() + 60000); // 1分後に通知
            } else {
                Toast.makeText(this, "タスク名と期限日を入力してください！", Toast.LENGTH_SHORT).show();
            }
        });
    }

    // Firebaseにタスクを保存
    private void addTaskToDatabase(String taskName, String dueDate) {
        String taskId = databaseReference.push().getKey();
        Map<String, Object> taskData = new HashMap<>();
        taskData.put("name", taskName);
        taskData.put("dueDate", dueDate);

        if (taskId != null) {
            databaseReference.child(taskId).setValue(taskData)
                    .addOnSuccessListener(aVoid -> {
                        Toast.makeText(this, "タスクが追加されました！", Toast.LENGTH_SHORT).show();
                    })
                    .addOnFailureListener(e -> {
                        Log.e("SmartToDo", "タスク追加失敗", e);
                    });
        }
    }

    // 期限通知を設定
    private void setReminder(String taskName, long dueDateMillis) {
        AlarmManager alarmManager = (AlarmManager) getSystemService(Context.ALARM_SERVICE);
        Intent intent = new Intent(this, ReminderReceiver.class);
        intent.putExtra("taskName", taskName);

        PendingIntent pendingIntent = PendingIntent.getBroadcast(this, 0, intent, PendingIntent.FLAG_UPDATE_CURRENT);

        if (alarmManager != null) {
            alarmManager.set(AlarmManager.RTC_WAKEUP, dueDateMillis, pendingIntent);
        }
    }
}
import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;

import androidx.core.app.NotificationCompat;
import androidx.core.app.NotificationManagerCompat;

public class ReminderReceiver extends BroadcastReceiver {
    @Override
    public void onReceive(Context context, Intent intent) {
        String taskName = intent.getStringExtra("taskName");

        NotificationCompat.Builder builder = new NotificationCompat.Builder(context, "SmartToDoChannel")
                .setSmallIcon(R.drawable.ic_notification)
                .setContentTitle("期限通知")
                .setContentText(taskName + " の期限が近づいています。")
                .setPriority(NotificationCompat.PRIORITY_HIGH);

        NotificationManagerCompat notificationManager = NotificationManagerCompat.from(context);
        notificationManager.notify(1, builder.build());
    }
}
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <EditText
        android:id="@+id/task_name_input"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="タスク名を入力" />

    <EditText
        android:id="@+id/task_due_date_input"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="期限日を入力 (YYYY-MM-DD)" />

    <Button
        android:id="@+id/add_task_button"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="タスクを追加" />

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recycler_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_marginTop="16dp" />
</LinearLayout>
