# TagTime

This is a simple terminal utility to track durations of tasks. 
Tasks can be tagged with various tags so they can be queried by them later.

## TODOs

- [x] major renaming of API functions
- [x] stdout helper for printf
- [x] MEM_ARENA_SCOPE paramter parsing with &?

### MEM Rework 

- [x] one instance where platform local temp mem is used for persistent storage
      of a string
- [x] mem_arena_create in string usage code
      instead of using a stringbuilder for number to string functions create the
      string inline of the stringbuilder
      then create abstractions directly returning string
- [x] when scoped arena is created of an arena it should not be possible to use 
      the normal arena for allocations
      use defer loop to create scoped arenas and mark current arena with a flag
- [x] restructure mem_arena API
      renaming by having the subject first e.g.: mem_arena_create

### General

- [ ] time.c API is very bad
- [ ] time.c inner workings are very bad. Knowledge is required when working
      with data structure. Implement some Abstractions to make statistics easier.
- [ ] potentially rewrite the save format to support alternative "array" memory
      layout
- [ ] bug in cli parser, does not stop upon - in multiple arguments. Intentional?
- [x] further related tags when querying entries
- [x] sort tags by last used, etc...


## Features

- time tracking entry can be tagged with 1 to n tags
- tracked times can be queried by tags either outputting all recorded entries
    or a total sum
- times and tags are stored in a given file
- CLI interface 
- basic editing of entries (deleting a record, add / remove a tag from an entry)

### Time Tracking Entries

Duration stored in minutes (32 or 64 bit). 
A Timestamp for the entry is stored (`time()`) (64 bit).

This results to either 96 or 128 bit per entry. This means 1 MB of storage 
can store either 10922 or 8192 entries.




