# ESA-todolist
# Urgent Task Stack - LIFO (Last In, First Out)

class UrgentTaskStack:
    def __init__(self):
        # Using a Python list as the stack storage
        self.stack = []

    def push(self, task):
        """Add a new task to the top of the stack."""
        self.stack.append(task)
        print(f"Task added: {task}")

    def pop(self):
        """Remove and return the most recently added (top) task."""
        if not self.stack:
            print("The stack is empty. No task to remove.")
            return None
        removed_task = self.stack.pop()
        print(f"Task removed/completed: {removed_task}")
        return removed_task

    def view_top(self):
        """Show the task currently at the top without removing it."""
        if not self.stack:
            print("The stack is empty.")
            return None
        print(f"Top task: {self.stack[-1]}")
        return self.stack[-1]

    def display_all(self):
        """Display all tasks currently in the stack."""
        if not self.stack:
            print("No tasks in the stack.")
        else:
            print("Current tasks (Top to Bottom):")
            for task in reversed(self.stack):
                print(f"- {task}")


# Example usage:
if __name__ == "__main__":
    urgent = UrgentTaskStack()

    urgent.push("Task A")
    urgent.push("Task B")
    urgent.push("Task C")

    urgent.display_all()
    urgent.pop()     # Should remove Task C
    urgent.view_top()
