In the outgoing class:

                  public void onClick(View v) {

                        Intent i = new Intent(getApplicationContext(),
                                AnyActivity.class);
                            i.putExtra("taskId", taskId);
                        startActivity(i);
                    }

In the incoming class:

    Bundle extras = getIntent().getExtras();
	        if (extras != null) {
	            String userId = extras.getString("taskId");
	        }


-> necessary for maintaining user session