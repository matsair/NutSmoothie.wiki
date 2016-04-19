**We should use the Task object instead of the taskId!**

In the outgoing class:

                  public void onClick(View v) {

                        Intent i = new Intent(getApplicationContext(),
                                AnyActivity.class);
                            i.putExtra("~~taskId~~ task", ~~taskId~~ task);
                        startActivity(i);
                    }

In the incoming class:

    Bundle extras = getIntent().getExtras();
	        if (extras != null) {
	            ~~String~~ Task user~~Id~~Task = extras.getString("~~taskid~~ task");
	        }


-> necessary for maintaining user session