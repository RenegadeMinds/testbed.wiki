# Hello World with SQLite

In this Hello World tutorial we look at using SQLite in libxayagame.

There are several advantages:

- You don't need to create undo data
- You don't need to create a backwards callback
- All your reorg work is done for you **automatically** through libxayagame!

Much of what is in this tutorial is already covered in the [Hello World in C++ tutorial](Hello-World-C--), so we won't go over that again. If you've not already finished the Hello World in C++ tutorial, you may wish to do so before proceeding.

What we will cover here are the differences between the Hello World in C++ tutorial's hello.cpp and the hellosqlite.cpp file for this tutorial.

## Includes

The first differences for hellosqlite.cpp are some new includes:

	```c++
	#include <xayagame/sqlitegame.hpp>
	#include <sqlite3.h>
	```

These include the sqlitegame classes in libxayagame and the actual SQLite 3 database software. 

Also, instead of `#include <sstream>`, in this tutorial we use `#include <string>`.

## DEFINE_xxx

Recall from the previous tutorial that we must set a storage type. Here we will simply delete that part from the previous tutorial because we know that we're going to use SQLite. So the following:

	```c++
	DEFINE_string (storage_type, "memory",
				   "The type of storage to use for game data"
				   " (memory, sqlite or lmdb)");
	```

Is removed in hellosqlite.cpp. 

## Helper Methods

To work with SQLite, we need a couple methods to [bind strings](https://sqlite.org/c3ref/bind_blob.html) in a [SQLite prepared statement](https://sqlite.org/c3ref/stmt.html) and to get a column string value from a SQLite statement. (Refer to the links for SQLite documentation. See [SQLITE_TRANSIENT](https://sqlite.org/c3ref/c_static.html) here.)
	
	```c++
	void
	BindString (sqlite3_stmt* stmt, const int ind, const std::string& val)
	{
	  CHECK_EQ (sqlite3_bind_text (stmt, ind, &val[0], val.size (),
								   SQLITE_TRANSIENT),
				SQLITE_OK);
	}
	```

Our returned value from `BindString` is stored in `val`. 

In `GetStringColumn` we call [`sqlite3_column_text`](https://sqlite.org/c3ref/column_blob.html) to get the column and then cast and return the column. 

	```c++
	std::string
	GetStringColumn (sqlite3_stmt* stmt, const int ind)
	{
	  const unsigned char* str = sqlite3_column_text (stmt, ind);
	  return reinterpret_cast<const char*> (str);
	}
	```

We'll use these methods later when we get to the main method.

## HelloWorld Class

In the previous tutorial, we used a CachingGame.

	class HelloWorld : public xaya::CachingGame

However, SQLiteGame offers many advantages, and that's what this tutorial is about.

	class HelloWorld : public xaya::SQLiteGame

From this point on, our HelloWorld class will be radically different than previously. 

Recall our methods in the previous tutorial:

```c++
	xaya::GameStateData GetInitialStateInternal (unsigned& height, 
			std::string& hashHex) override
	xaya::GameStateData UpdateState (const xaya::GameStateData& oldState,
			const Json::Value& blockData) override 
	Json::Value GameStateToJson (const xaya::GameStateData& state) override
```

This time around, our HelloWorld class will look like this:

```c++
	void SetupSchema (sqlite3* db) override
	void GetInitialStateBlock (unsigned& height, 
			std::string& hashHex) const override
	void InitialiseState (sqlite3* db) override
	void UpdateState (sqlite3* db, 
			const Json::Value& blockData) override
	Json::Value GetStateAsJson (sqlite3* db) override
```

Note that again, all of these methods are overrides of libxayagame methods. 

### SetupSchema






