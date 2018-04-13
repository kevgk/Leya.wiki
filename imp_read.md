# imp_read
## Syntax
    imp_read(table, column, row)

## Description
Reads a field from the database and returns the value.

## Returns
 - **String** function finished successfully
 - **-1** row doesn't exist

## Example
    playerRank := imp_read("users", "improv3d", "rank")
    msgbox, This player is rank %playerRank%