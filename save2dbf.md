## Save2DBF

The function save2dbf creates a dbf file from the result set of the sql it was passed with. The SQL could be run not necessarily on a fox database (haven't tested though!)

Are there situations where this function is useful?

Anyway I  needed one and googled and binged a lot but couldn't find one. There were many that saves to CSV. I needed one that saves to DBF. I had a program that loads a set of queries from a text file then execute the set one by one. 

There's a collection of lot of such query sets, kept in a CSV file which has just two columns, viz, purpose and SQL. The CSV file has many quoted pairs of **purpose** and **SQL** separated by a comma and enclosed in quotes. 

The SQL can be a single query. It can also be a set of queries, each separated by @@ symbol. The result of the first query will be saved as pqry.dbf by the program. Next query will have its results saved as pqry2, next as pqry3 and so on. The advantage is we can extract a subset of large databases, save it as table, then do query on it. This method helped to get results that otherwise would need to be sometimes very expensive or almost impossible. It also allow us to be very easy to optimize the query for faster results.

***
<pre>

#
# save2dbf() function executes and saves the resultset of a query to a dbf file
#
# raf2code@gmail.com
# 2018-oct-10

import dbf  
import pypyodbc

def save2dbf(rs_cur, dbf_cur, sql, f_name):
# rs_cur : cursor object to execute the sql. Need not be dbf. 
# dbf_cur: cursor object for dbf
# sql    : the sql query to be executed using rs_cur 
# f_name : the target file where the result would be saved

	cols = cur.execute(sql).description

	c1 = f_name # "f:/tt1.dbf"
	c2 = ''

	for col in cols:
	#	print(col)

`		col_type = str(col[1]).strip('<class ')`

		if col_type == "'bool'>":
			col_type = 'L'

`		col_type = str(col[1]).strip('<class ')`

		if col_type == "'bool'>":
			col_type = 'L'
		if col_type == "'str'>":
			col_type = 'C(' + str(col[2]) + ')'
		if col_type == "'datetime.date'>":
			col_type = 'D'
		if col_type == "'decimal.Decimal'>":
			col_type = 'N(' + str(col[2]) + ','+ str(col[5]) + ')'
		c2= c2 +  col[0] + ' ' + col_type + '; '

	c2 = c2.strip(';\t') 

#	print('\n',c2,'\n')

	t1 = dbf.Table(c1, c2)
	t1.open(mode=dbf.READ_WRITE)

	#Index creation is to be explored

	rows = cur.execute(sql)

	for r in rows:
		t1.append(r)

fc = pypyodbc.connect('DSN=fleet')
cur = fc.cursor()
save2dbf(cur, cur, 'select * from sample.dbf', 'f://res_set.dbf')

</code>

