# A sample code on how to use dbf library
#
# As copied from https://pythonhosted.org/dbf/



<pre>
#
# A sample code on how to use dbf library
#
# As copied from https://pythonhosted.org/dbf/

import dbf

tbl = dbf.Table('temptable', 'name C(30); age N(3,0); birth D')

tbl.open(mode=dbf.READ_WRITE)

for datum in (
	('John Doe', 31, dbf.Date(1979, 9,13)),
	('Ethan Furman', 102, dbf.Date(1909, 4, 1)),
	('Jane Smith', 57, dbf.Date(1954, 7, 2)),
	('John Adams', 44, dbf.Date(1967, 1, 9)),
	):
	tbl.append(datum)

for record in tbl:
            print ("%s was born on %s, so s/he is %d years of age" % (record.name, record.birth, record.age))

</pre>