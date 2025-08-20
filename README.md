#include <iostream>
#include <vector>
#include <string>
using namespace std;

int main() {
    vector<string> tasks;
    int choice;
    string task;
    int index;

    do {
        cout << "\n===== TO-DO LIST =====" << endl;
        cout << "1. Add Task" << endl;
        cout << "2. View Tasks" << endl;
        cout << "3. Delete Task" << endl;
        cout << "4. Exit" << endl;
        cout << "Enter your choice: ";
        cin >> choice;
        cin.ignore();  // clear input buffer

        switch (choice) {
            case 1:
                cout << "Enter task: ";
                getline(cin, task);
                tasks.push_back(task);
                cout << "Task added!" << endl;
                break;

            case 2:
                cout << "\nYour Tasks:" << endl;
                if (tasks.empty()) {
                    cout << "No tasks yet." << endl;
                } else {
                    for (size_t i = 0; i < tasks.size(); i++) {
                        cout << i + 1 << ". " << tasks[i] << endl;
                    }
                }
                break;

            case 3:
                cout << "Enter task number to delete: ";
                cin >> index;
                if (index >= 1 && index <= (int)tasks.size()) {
                    tasks.erase(tasks.begin() + index - 1);
                    cout << "Task deleted!" << endl;
                } else {
                    cout << "Invalid task number!" << endl;
                }
                break;

            case 4:
                cout << "Exiting... Goodbye!" << endl;
                break;

            default:
                cout << "Invalid choice, try again!" << endl;
        }
    } while (choice != 4);

    return 0;
}
