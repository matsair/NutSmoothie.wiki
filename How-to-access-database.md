Example how to use a data source.    

    TaskDataSource taskDataSource;
    
    // Initialize data source
    taskDataSource = new TaskDataSource(this);
    taskDataSource.open();

    // Then access the datasource
    taskDataSource.addTask(new Task("Buy nutz", 100));
    List<Task> tasks = taskDataSource.getAllTasks();
    
    // Close when done
    taskDataSource.close()
