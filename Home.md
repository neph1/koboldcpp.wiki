To use this you need to 'make' it. Follow the readme on instructions on how to do that.

This fork is 'gifted' with a few extra abilities. It currently has 3 'extensions'

1. It can ask for the date.

2. It can 'remember things' from a vector db (chroma)

3. It can do static searches against api.duckduckgo.com

It can currently only (safely) run one 'extension' at a time. (May change if someone actually wants it)

Run with --extensions "chroma_db" OR "date_and_time" OR "web_search"

It can run them all, then add a space between each, but their context might be replaced by the following extension.

Then the trick is to make them actually use the tool. Chroma db is easy, since it will look for anything that is currently in the last section of the prompt (after any stop_section) in the db.

The date_and_time extension requires there to be a "### Response:" tag, and then "[date_time]"

Web search likewise requires "### Response:" and then "[search: what_to_search_for]"


