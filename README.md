# task-executor-script
def assign_task(task_description: str):
    """
    Assigns a task and prints a clear instruction.
    
    Args:
        task_description (str): A brief description of the task to be executed.
    """
    print(f"TASK ASSIGNED: Please proceed with the following instruction:")
    print(f"-> {task_description}")

# Example of how to use the function
if __name__ == "__main__":
    assign_task("Refactor the user authentication module to improve security.")
