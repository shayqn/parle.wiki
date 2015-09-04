Here’s a file-by-file breakdown of what’s going on.

## parle.py
### defines the routes, calls the appropriate functions, and declares/runs the app

This module (file) has really been slimmed down to just be a central controller. All logic that doesn’t directly have to do with the Flask app itself or the routes has been organized into the files below. It imports functions as it needs them from those other modules. It should be pretty easy to follow along - the only changes I’d imagine we’d be making to this for a while are adding routes if necessary. The routes that take IDs also now specify a type for the ID (<int:).

## settings.py
### database credential storage

The database credentials. Exists for the sole purpose of not exposing this information on GitHub, instead settings-example.py is included.

## database.py
### connects to the database, creates the cursor object

Uses settings.py to make a database connection. The database connection and cursor creation was separated out into its own module so that they could be easily accessed from other modules with a simple “from database import cursor”. This allows us to interact from the database from any file we want without having to redo connections or pass everything as arguments. 

Our psycopg2 cursor is a RealDictCursor. This essentially means our database results are now returned in the form of Python dictionaries, not tuples (see [psycopg/docs/extras.html#real-dictionary-cursor](http://initd.org/psycopg/docs/extras.html#real-dictionary-cursor)). There are two main reasons for this: one is that it preserves the key-value pairing instead of just the values. Dictionary results come through as {‘name’=nameValue, ‘id’=idValue} whereas tuples represent as just (nameValue, idValue) with no identifying keys. This change allows us to address values by their key (eg. print result[‘name’] instead of print result[X] where X is the index of the desired field). The second main reason is that by fetching the results in this form they convert very naturally to JSON, which is what we’re using to send information to the frontend. Really cuts down on work there. It does, however, mean you can no longer access the information via indices.

## politicians.py
### all politician/profile related functions

Functions that have to do with politician info are in this module (of which there are only 2 right now).

Important notes:

* write query so that parameters are passed the way psycopg2 wants them to be instead of string concatenation. http://initd.org/psycopg/docs/usage.html#passing-parameters-to-sql-queries has the best information on this and is worth a read, but I’m essentially just using the method shown at the bottom of the section [psycopg/docs/usage.html#the-problem-with-the-query-parameters](http://initd.org/psycopg/docs/usage.html#the-problem-with-the-query-parameters)
* This function I think is our main concern right now. Anything you build into a dictionary of data for the politician id given I can use on the display end. Right now it still just returns bill IDs as it did before, which the display end can use to request more information about them (see bills.py). Obviously we’d also want to add other things like the politician’s recorded vote. This would probably be best done through join queries.
* You can see an example of how a join query is used to create an initial dictionary->JSON array of data in get_initial_json. This is a function to get the initial list of names/parties/photos for displaying and searching as soon as one loads. It initially was intended to write a file that would then be cached as that information hardly ever changes (except when someone’s elected/steps down), reducing our database requests. However, it also returns a jsonify’d dictionary, which is what its using right now because PyCharm is doing weird stuff with files writes. When the homepage loads it sends a request to /initialize (which is the route defined for this function in parle.py) and gets the results in return.

## bills.py
### all bill related functions

The same sort of idea as politicians.py, but nothing’s really implemented yet. The idea would be that as the interface gets the list of associated bill/vote IDs from get_pol_json it sends requests to /bill/<bill_id> to get more information for display - the name, the bill text, the date, etc. You can generate the query for this. This file also serves as a template for any additional modules of things we might want to fetch (votes?).