# Random Example Queries

insert into { testtable }
{ ( test1, test2 )
values
( 1, '2020-03-14') }
for participant  { local } ;

insert into { t1 }
{ ( col1 )
values
( 999 )}
for participant  { 127.0.0.1:525 } ;

select { * }
from { testtable };

DELETE FROM { t1 };
