**We should use the Task object instead of the taskId!**

In the outgoing class:

                  public void onClick(View v) {

                        Intent i = new Intent(getApplicationContext(),
                                AnyActivity.class);
                            i.putExtra("task", task);
                        startActivity(i);
                    }

In the incoming class:

    Bundle extras = getIntent().getExtras();
	        if (extras != null) {
	            Task userTask = extras.getString("task");
	        }


-> necessary for maintaining user session