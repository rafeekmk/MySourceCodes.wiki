## [Save2DBF](https://github.com/rafeekmk/MySourceCodes/blob/master/save2dbf.zip)

The function save2dbf creates a dbf file from the result set of the sql it was passed with. The SQL could be run not necessarily on a fox database (haven't tested though!)

Are there situations where this function is useful?

Anyway I  needed one and googled and binged a lot but couldn't find one. There were many that saves to CSV. I needed one that saves to DBF. I had a program that loads a set of queries from a text file then execute the set one by one. 

There's a collection of lot of such query sets, kept in a CSV file which has just two columns, viz, purpose and SQL. The CSV file has many quoted pairs of **purpose** and **SQL** separated by a comma and enclosed in quotes. 

The SQL can be a single query. It can also be a set of queries, each separated by @@ symbol. The result of the first query will be saved as pqry.dbf by the program. Next query will have its results saved as pqry2, next as pqry3 and so on. The advantage is we can extract a subset of large databases, save it as table, then do query on it. This method helped to get results that otherwise would need to be sometimes very expensive or almost impossible. It also allow us to be very easy to optimize the query for faster results.
