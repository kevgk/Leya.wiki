# imp_read
## Syntax
    imp_read(table, column, row)

## Description
Reads a field from the database and returns the value.

## Example
    playerRank := imp_read("users", "improv3d", "rank")
    msgbox, This player is rank %playerRank%