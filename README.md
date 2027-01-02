# db-error-repro

Reproduce-and-fix SQL scripts for **477 database errors** (5506 causes) across Oracle Database, PostgreSQL and MySQL.

Every script here was actually run: a fresh container reproduces the error, a diagnostic query confirms the cause, the fix is applied, and the original statement is re-run without error. The outputs in each file are copied from that run.

Explanations and FAQs in English, Korean and Japanese: **https://errorfixlab.96ssg.com/**

| Database | Lab image |
|---|---|
| Oracle Database | `gvenzl/oracle-free:23-slim` |
| PostgreSQL | `postgres:17` |
| MySQL | `mysql:8.4` |

## Oracle Database (224)

| Error | Cause count | Write-up |
|---|---|---|
| [ORA-00001: unique constraint violated](oracle/ora-00001.md) | 24 | [site](https://errorfixlab.96ssg.com/en/ora-00001/) |
| [ORA-00054: resource busy and acquire with NOWAIT specified or timeout expired](oracle/ora-00054.md) | 35 | [site](https://errorfixlab.96ssg.com/en/ora-00054/) |
| [ORA-00060: deadlock detected while waiting for resource](oracle/ora-00060.md) | 24 | [site](https://errorfixlab.96ssg.com/en/ora-00060/) |
| [ORA-00900: invalid SQL statement](oracle/ora-00900.md) | 13 | [site](https://errorfixlab.96ssg.com/en/ora-00900/) |
| [ORA-00902: invalid datatype](oracle/ora-00902.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-00902/) |
| [ORA-00903: invalid table name](oracle/ora-00903.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-00903/) |
| [ORA-00904: invalid identifier](oracle/ora-00904.md) | 30 | [site](https://errorfixlab.96ssg.com/en/ora-00904/) |
| [ORA-00905: missing keyword](oracle/ora-00905.md) | 26 | [site](https://errorfixlab.96ssg.com/en/ora-00905/) |
| [ORA-00906: missing left parenthesis](oracle/ora-00906.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-00906/) |
| [ORA-00907: missing right parenthesis](oracle/ora-00907.md) | 26 | [site](https://errorfixlab.96ssg.com/en/ora-00907/) |
| [ORA-00908: Unexpected token after IS or IS NOT, when expecting a predicate](oracle/ora-00908.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-00908/) |
| [ORA-00909: invalid number of arguments](oracle/ora-00909.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-00909/) |
| [ORA-00910: specified length too long for its datatype](oracle/ora-00910.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-00910/) |
| [ORA-00911: invalid character](oracle/ora-00911.md) | 5 | [site](https://errorfixlab.96ssg.com/en/ora-00911/) |
| [ORA-00913: too many values](oracle/ora-00913.md) | 26 | [site](https://errorfixlab.96ssg.com/en/ora-00913/) |
| [ORA-00917: missing comma](oracle/ora-00917.md) | 26 | [site](https://errorfixlab.96ssg.com/en/ora-00917/) |
| [ORA-00918: column ambiguously specified](oracle/ora-00918.md) | 30 | [site](https://errorfixlab.96ssg.com/en/ora-00918/) |
| [ORA-00920: invalid relational operator](oracle/ora-00920.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-00920/) |
| [ORA-00922: missing or invalid option](oracle/ora-00922.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-00922/) |
| [ORA-00923: FROM keyword not found where expected](oracle/ora-00923.md) | 23 | [site](https://errorfixlab.96ssg.com/en/ora-00923/) |
| [ORA-00924: missing BY keyword](oracle/ora-00924.md) | 12 | [site](https://errorfixlab.96ssg.com/en/ora-00924/) |
| [ORA-00925: missing INTO keyword](oracle/ora-00925.md) | 9 | [site](https://errorfixlab.96ssg.com/en/ora-00925/) |
| [ORA-00927: missing equal sign](oracle/ora-00927.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-00927/) |
| [ORA-00928: SELECT keyword missing](oracle/ora-00928.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-00928/) |
| [ORA-00932: inconsistent datatypes](oracle/ora-00932.md) | 13 | [site](https://errorfixlab.96ssg.com/en/ora-00932/) |
| [ORA-00934: group function is not allowed here](oracle/ora-00934.md) | 5 | [site](https://errorfixlab.96ssg.com/en/ora-00934/) |
| [ORA-00936: missing expression](oracle/ora-00936.md) | 31 | [site](https://errorfixlab.96ssg.com/en/ora-00936/) |
| [ORA-00937: not a single-group group function](oracle/ora-00937.md) | 24 | [site](https://errorfixlab.96ssg.com/en/ora-00937/) |
| [ORA-00938: not enough arguments for function](oracle/ora-00938.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-00938/) |
| [ORA-00939: too many arguments for function](oracle/ora-00939.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-00939/) |
| [ORA-00942: table or view does not exist](oracle/ora-00942.md) | 28 | [site](https://errorfixlab.96ssg.com/en/ora-00942/) |
| [ORA-00947: not enough values](oracle/ora-00947.md) | 28 | [site](https://errorfixlab.96ssg.com/en/ora-00947/) |
| [ORA-00955: name is already used by an existing object](oracle/ora-00955.md) | 26 | [site](https://errorfixlab.96ssg.com/en/ora-00955/) |
| [ORA-00957: duplicate column name](oracle/ora-00957.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-00957/) |
| [ORA-00959: tablespace 'ERP_DATA' does not exist](oracle/ora-00959.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-00959/) |
| [ORA-00972: identifier is too long (exceeds the maximum length of 128 bytes)](oracle/ora-00972.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-00972/) |
| [ORA-00979: not a GROUP BY expression](oracle/ora-00979.md) | 27 | [site](https://errorfixlab.96ssg.com/en/ora-00979/) |
| [ORA-00980: synonym translation is no longer valid](oracle/ora-00980.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-00980/) |
| [ORA-00984: column not allowed here](oracle/ora-00984.md) | 24 | [site](https://errorfixlab.96ssg.com/en/ora-00984/) |
| [ORA-00990: missing or invalid privilege](oracle/ora-00990.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-00990/) |
| [ORA-00997: illegal use of LONG datatype](oracle/ora-00997.md) | 17 | [site](https://errorfixlab.96ssg.com/en/ora-00997/) |
| [ORA-01000: maximum open cursors for session exceeded](oracle/ora-01000.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-01000/) |
| [ORA-01002: fetch out of sequence](oracle/ora-01002.md) | 7 | [site](https://errorfixlab.96ssg.com/en/ora-01002/) |
| [ORA-01006: Bind variable does not exist](oracle/ora-01006.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-01006/) |
| [ORA-01007: variable not in select list](oracle/ora-01007.md) | 2 | [site](https://errorfixlab.96ssg.com/en/ora-01007/) |
| [ORA-01008: not all variables bound](oracle/ora-01008.md) | 29 | [site](https://errorfixlab.96ssg.com/en/ora-01008/) |
| [ORA-01017: invalid credential or not authorized; logon denied](oracle/ora-01017.md) | 26 | [site](https://errorfixlab.96ssg.com/en/ora-01017/) |
| [ORA-01031: insufficient privileges](oracle/ora-01031.md) | 27 | [site](https://errorfixlab.96ssg.com/en/ora-01031/) |
| [ORA-01045: Login denied. User does not have CREATE SESSION privilege](oracle/ora-01045.md) | 12 | [site](https://errorfixlab.96ssg.com/en/ora-01045/) |
| [ORA-01086: savepoint never established in this session or is invalid](oracle/ora-01086.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-01086/) |
| [ORA-01400: cannot insert NULL into (column)](oracle/ora-01400.md) | 26 | [site](https://errorfixlab.96ssg.com/en/ora-01400/) |
| [ORA-01401: inserted value too large for column](oracle/ora-01401.md) | 4 | [site](https://errorfixlab.96ssg.com/en/ora-01401/) |
| [ORA-01403: no data found](oracle/ora-01403.md) | 25 | [site](https://errorfixlab.96ssg.com/en/ora-01403/) |
| [ORA-01407: cannot update (column) to NULL](oracle/ora-01407.md) | 21 | [site](https://errorfixlab.96ssg.com/en/ora-01407/) |
| [ORA-01408: such column list already indexed](oracle/ora-01408.md) | 16 | [site](https://errorfixlab.96ssg.com/en/ora-01408/) |
| [ORA-01410: The ROWID is invalid.](oracle/ora-01410.md) | 13 | [site](https://errorfixlab.96ssg.com/en/ora-01410/) |
| [ORA-01416: two tables cannot be outer-joined to each other](oracle/ora-01416.md) | 7 | [site](https://errorfixlab.96ssg.com/en/ora-01416/) |
| [ORA-01418: specified index does not exist](oracle/ora-01418.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-01418/) |
| [ORA-01422: exact fetch returned more than the requested number of rows](oracle/ora-01422.md) | 30 | [site](https://errorfixlab.96ssg.com/en/ora-01422/) |
| [ORA-01426: numeric overflow](oracle/ora-01426.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-01426/) |
| [ORA-01427: single-row subquery returns more than one row](oracle/ora-01427.md) | 27 | [site](https://errorfixlab.96ssg.com/en/ora-01427/) |
| [ORA-01428: argument is out of range](oracle/ora-01428.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-01428/) |
| [ORA-01430: column being added already exists in table](oracle/ora-01430.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-01430/) |
| [ORA-01436: CONNECT BY loop in user data](oracle/ora-01436.md) | 6 | [site](https://errorfixlab.96ssg.com/en/ora-01436/) |
| [ORA-01438: value larger than specified precision allowed for this column](oracle/ora-01438.md) | 19 | [site](https://errorfixlab.96ssg.com/en/ora-01438/) |
| [ORA-01439: column to be modified must be empty to change datatype](oracle/ora-01439.md) | 17 | [site](https://errorfixlab.96ssg.com/en/ora-01439/) |
| [ORA-01440: column to be modified must be empty to decrease precision or scale](oracle/ora-01440.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-01440/) |
| [ORA-01441: cannot decrease column length because some value is too big](oracle/ora-01441.md) | 16 | [site](https://errorfixlab.96ssg.com/en/ora-01441/) |
| [ORA-01442: column to be modified to NOT NULL is already NOT NULL](oracle/ora-01442.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-01442/) |
| [ORA-01449: Column contains NULL values. Cannot alter column to NOT NULL.](oracle/ora-01449.md) | 11 | [site](https://errorfixlab.96ssg.com/en/ora-01449/) |
| [ORA-01451: column to be modified to NULL cannot be modified to NULL](oracle/ora-01451.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-01451/) |
| [ORA-01452: cannot CREATE UNIQUE INDEX; duplicate keys found](oracle/ora-01452.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-01452/) |
| [ORA-01465: invalid hex number](oracle/ora-01465.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-01465/) |
| [ORA-01466: unable to read data - table definition has changed](oracle/ora-01466.md) | 11 | [site](https://errorfixlab.96ssg.com/en/ora-01466/) |
| [ORA-01471: cannot create a synonym with same name as object](oracle/ora-01471.md) | 2 | [site](https://errorfixlab.96ssg.com/en/ora-01471/) |
| [ORA-01476: divisor is equal to zero](oracle/ora-01476.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-01476/) |
| [ORA-01481: invalid number format model](oracle/ora-01481.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-01481/) |
| [ORA-01489: result of string concatenation is too long](oracle/ora-01489.md) | 19 | [site](https://errorfixlab.96ssg.com/en/ora-01489/) |
| [ORA-01502: index or partition of such index is in unusable state](oracle/ora-01502.md) | 19 | [site](https://errorfixlab.96ssg.com/en/ora-01502/) |
| [ORA-01536: space quota exceeded for tablespace](oracle/ora-01536.md) | 17 | [site](https://errorfixlab.96ssg.com/en/ora-01536/) |
| [ORA-01555: snapshot too old: rollback segment too small](oracle/ora-01555.md) | 23 | [site](https://errorfixlab.96ssg.com/en/ora-01555/) |
| [ORA-01652: unable to extend (grow) temp segment in tablespace](oracle/ora-01652.md) | 22 | [site](https://errorfixlab.96ssg.com/en/ora-01652/) |
| [ORA-01653: unable to extend table (tablespace is full)](oracle/ora-01653.md) | 25 | [site](https://errorfixlab.96ssg.com/en/ora-01653/) |
| [ORA-01654: unable to extend index by N in tablespace](oracle/ora-01654.md) | 17 | [site](https://errorfixlab.96ssg.com/en/ora-01654/) |
| [ORA-01658: unable to create INITIAL extent for table in tablespace](oracle/ora-01658.md) | 20 | [site](https://errorfixlab.96ssg.com/en/ora-01658/) |
| [ORA-01659: unable to allocate MINEXTENTS beyond 1 in tablespace](oracle/ora-01659.md) | 11 | [site](https://errorfixlab.96ssg.com/en/ora-01659/) |
| [ORA-01720: grant option does not exist](oracle/ora-01720.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-01720/) |
| [ORA-01722: invalid number / unable to convert string value to a number](oracle/ora-01722.md) | 29 | [site](https://errorfixlab.96ssg.com/en/ora-01722/) |
| [ORA-01723: zero-length columns are not allowed](oracle/ora-01723.md) | 2 | [site](https://errorfixlab.96ssg.com/en/ora-01723/) |
| [ORA-01732: data manipulation operation not legal on this view](oracle/ora-01732.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-01732/) |
| [ORA-01733: virtual column not allowed here](oracle/ora-01733.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-01733/) |
| [ORA-01735: invalid ALTER TABLE option](oracle/ora-01735.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-01735/) |
| [ORA-01740: missing double quote in identifier](oracle/ora-01740.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-01740/) |
| [ORA-01752: cannot delete from view without exactly one key-preserved table](oracle/ora-01752.md) | 13 | [site](https://errorfixlab.96ssg.com/en/ora-01752/) |
| [ORA-01756: quoted string not properly terminated](oracle/ora-01756.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-01756/) |
| [ORA-01758: table must be empty to add mandatory (NOT NULL) column](oracle/ora-01758.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-01758/) |
| [ORA-01775: synonym resolves to itself due to circular translation](oracle/ora-01775.md) | 16 | [site](https://errorfixlab.96ssg.com/en/ora-01775/) |
| [ORA-01776: cannot modify more than one base table through a join view](oracle/ora-01776.md) | 13 | [site](https://errorfixlab.96ssg.com/en/ora-01776/) |
| [ORA-01779: cannot modify a column which maps to a non key-preserved table](oracle/ora-01779.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-01779/) |
| [ORA-01789: query block has incorrect number of result columns](oracle/ora-01789.md) | 16 | [site](https://errorfixlab.96ssg.com/en/ora-01789/) |
| [ORA-01790: expression must have same datatype as corresponding expression](oracle/ora-01790.md) | 17 | [site](https://errorfixlab.96ssg.com/en/ora-01790/) |
| [ORA-01791: not a SELECTed expression](oracle/ora-01791.md) | 12 | [site](https://errorfixlab.96ssg.com/en/ora-01791/) |
| [ORA-01792: maximum number of columns in a table or view is 1000](oracle/ora-01792.md) | 13 | [site](https://errorfixlab.96ssg.com/en/ora-01792/) |
| [ORA-01795: maximum number of expressions in a list is 1000 (65535 on 26ai)](oracle/ora-01795.md) | 16 | [site](https://errorfixlab.96ssg.com/en/ora-01795/) |
| [ORA-01799: a column may not be outer-joined to a subquery](oracle/ora-01799.md) | 13 | [site](https://errorfixlab.96ssg.com/en/ora-01799/) |
| [ORA-01810: format code appears twice](oracle/ora-01810.md) | 18 | [site](https://errorfixlab.96ssg.com/en/ora-01810/) |
| [ORA-01821: date format not recognized](oracle/ora-01821.md) | 16 | [site](https://errorfixlab.96ssg.com/en/ora-01821/) |
| [ORA-01830: date format picture ends before converting entire input string](oracle/ora-01830.md) | 19 | [site](https://errorfixlab.96ssg.com/en/ora-01830/) |
| [ORA-01839: date not valid for month specified](oracle/ora-01839.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-01839/) |
| [ORA-01840: input value not long enough for date format](oracle/ora-01840.md) | 16 | [site](https://errorfixlab.96ssg.com/en/ora-01840/) |
| [ORA-01841: (full) year must be between -4713 and +9999, and not be 0](oracle/ora-01841.md) | 17 | [site](https://errorfixlab.96ssg.com/en/ora-01841/) |
| [ORA-01843: not a valid month / an invalid month was specified](oracle/ora-01843.md) | 29 | [site](https://errorfixlab.96ssg.com/en/ora-01843/) |
| [ORA-01847: day of month must be between 1 and last day of month](oracle/ora-01847.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-01847/) |
| [ORA-01849: hour must be between 1 and 12](oracle/ora-01849.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-01849/) |
| [ORA-01850: hour must be between 0 and 23](oracle/ora-01850.md) | 18 | [site](https://errorfixlab.96ssg.com/en/ora-01850/) |
| [ORA-01858: a non-numeric character was found where a numeric was expected](oracle/ora-01858.md) | 30 | [site](https://errorfixlab.96ssg.com/en/ora-01858/) |
| [ORA-01861: literal does not match format string](oracle/ora-01861.md) | 17 | [site](https://errorfixlab.96ssg.com/en/ora-01861/) |
| [ORA-01862: the numeric value does not match the length of the format item](oracle/ora-01862.md) | 16 | [site](https://errorfixlab.96ssg.com/en/ora-01862/) |
| [ORA-01873: the leading precision of the interval is too small](oracle/ora-01873.md) | 16 | [site](https://errorfixlab.96ssg.com/en/ora-01873/) |
| [ORA-01878: specified field not found in datetime or interval](oracle/ora-01878.md) | 13 | [site](https://errorfixlab.96ssg.com/en/ora-01878/) |
| [ORA-01882: time zone region not found](oracle/ora-01882.md) | 16 | [site](https://errorfixlab.96ssg.com/en/ora-01882/) |
| [ORA-01917: user or role 'APP_READ' does not exist](oracle/ora-01917.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-01917/) |
| [ORA-01918: user 'APP_USER' does not exist](oracle/ora-01918.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-01918/) |
| [ORA-01919: Role 'ERP_READ_ROLE' does not exist.](oracle/ora-01919.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-01919/) |
| [ORA-01920: user name 'APP_USER' conflicts with another user or role name](oracle/ora-01920.md) | 13 | [site](https://errorfixlab.96ssg.com/en/ora-01920/) |
| [ORA-01922: CASCADE must be specified to drop 'APP_OWNER'](oracle/ora-01922.md) | 13 | [site](https://errorfixlab.96ssg.com/en/ora-01922/) |
| [ORA-01940: cannot drop a user who is currently connected](oracle/ora-01940.md) | 16 | [site](https://errorfixlab.96ssg.com/en/ora-01940/) |
| [ORA-01950: The user has insufficient quota on tablespace](oracle/ora-01950.md) | 4 | [site](https://errorfixlab.96ssg.com/en/ora-01950/) |
| [ORA-02000: missing keyword (THEN, END, ON or USING, JOIN, AS, ROWS)](oracle/ora-02000.md) | 22 | [site](https://errorfixlab.96ssg.com/en/ora-02000/) |
| [ORA-02019: connection description for remote database not found](oracle/ora-02019.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-02019/) |
| [ORA-02260: table can have only one primary key](oracle/ora-02260.md) | 16 | [site](https://errorfixlab.96ssg.com/en/ora-02260/) |
| [ORA-02261: The unique or primary key already exists in the table](oracle/ora-02261.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-02261/) |
| [ORA-02264: name already used by an existing constraint](oracle/ora-02264.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-02264/) |
| [ORA-02266: unique/primary keys in table referenced by enabled foreign keys](oracle/ora-02266.md) | 11 | [site](https://errorfixlab.96ssg.com/en/ora-02266/) |
| [ORA-02267: column type incompatible with referenced column type](oracle/ora-02267.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-02267/) |
| [ORA-02270: no matching unique or primary key for this column-list](oracle/ora-02270.md) | 18 | [site](https://errorfixlab.96ssg.com/en/ora-02270/) |
| [ORA-02273: this unique/primary key is referenced by some foreign keys](oracle/ora-02273.md) | 13 | [site](https://errorfixlab.96ssg.com/en/ora-02273/) |
| [ORA-02275: such a referential constraint already exists in the table](oracle/ora-02275.md) | 4 | [site](https://errorfixlab.96ssg.com/en/ora-02275/) |
| [ORA-02287: sequence number not allowed here](oracle/ora-02287.md) | 4 | [site](https://errorfixlab.96ssg.com/en/ora-02287/) |
| [ORA-02289: sequence does not exist](oracle/ora-02289.md) | 18 | [site](https://errorfixlab.96ssg.com/en/ora-02289/) |
| [ORA-02290: check constraint violated](oracle/ora-02290.md) | 29 | [site](https://errorfixlab.96ssg.com/en/ora-02290/) |
| [ORA-02291: integrity constraint violated - parent key not found](oracle/ora-02291.md) | 31 | [site](https://errorfixlab.96ssg.com/en/ora-02291/) |
| [ORA-02292: integrity constraint violated - child record found](oracle/ora-02292.md) | 25 | [site](https://errorfixlab.96ssg.com/en/ora-02292/) |
| [ORA-02293: cannot validate - check constraint violated](oracle/ora-02293.md) | 9 | [site](https://errorfixlab.96ssg.com/en/ora-02293/) |
| [ORA-02296: cannot enable - null values found](oracle/ora-02296.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-02296/) |
| [ORA-02297: cannot disable constraint - dependencies exist](oracle/ora-02297.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-02297/) |
| [ORA-02298: cannot validate - parent keys not found](oracle/ora-02298.md) | 17 | [site](https://errorfixlab.96ssg.com/en/ora-02298/) |
| [ORA-02299: cannot validate (string.string) - duplicate keys found](oracle/ora-02299.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-02299/) |
| [ORA-02429: cannot drop index used for enforcement of unique/primary key](oracle/ora-02429.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-02429/) |
| [ORA-02437: cannot validate - primary key violated](oracle/ora-02437.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-02437/) |
| [ORA-02443: Cannot drop constraint - nonexistent constraint](oracle/ora-02443.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-02443/) |
| [ORA-02449: unique/primary keys in table referenced by foreign keys](oracle/ora-02449.md) | 12 | [site](https://errorfixlab.96ssg.com/en/ora-02449/) |
| [ORA-03046: string is not syntactically valid following](oracle/ora-03046.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-03046/) |
| [ORA-03047: number is not syntactically valid following ...](oracle/ora-03047.md) | 8 | [site](https://errorfixlab.96ssg.com/en/ora-03047/) |
| [ORA-03048: SQL reserved word is not syntactically valid following ...](oracle/ora-03048.md) | 28 | [site](https://errorfixlab.96ssg.com/en/ora-03048/) |
| [ORA-03049: SQL keyword is not syntactically valid following ...](oracle/ora-03049.md) | 21 | [site](https://errorfixlab.96ssg.com/en/ora-03049/) |
| [ORA-03050: invalid identifier: "..." is a reserved word](oracle/ora-03050.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-03050/) |
| [ORA-03062: missing comma or right parenthesis](oracle/ora-03062.md) | 4 | [site](https://errorfixlab.96ssg.com/en/ora-03062/) |
| [ORA-03083: Missing column or expression in the SET clause of an UPDATE statement](oracle/ora-03083.md) | 2 | [site](https://errorfixlab.96ssg.com/en/ora-03083/) |
| [ORA-03162: must appear in the GROUP BY clause or be used in an aggregate function as 'group_by_position_enabled' is FALSE](oracle/ora-03162.md) | 2 | [site](https://errorfixlab.96ssg.com/en/ora-03162/) |
| [ORA-04043: object does not exist](oracle/ora-04043.md) | 30 | [site](https://errorfixlab.96ssg.com/en/ora-04043/) |
| [ORA-04045: errors during recompilation or revalidation](oracle/ora-04045.md) | 1 | [site](https://errorfixlab.96ssg.com/en/ora-04045/) |
| [ORA-04063: view or package body has errors](oracle/ora-04063.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-04063/) |
| [ORA-04068: existing state of packages has been discarded](oracle/ora-04068.md) | 17 | [site](https://errorfixlab.96ssg.com/en/ora-04068/) |
| [ORA-04080: trigger 'ORDERS_BIU' does not exist](oracle/ora-04080.md) | 17 | [site](https://errorfixlab.96ssg.com/en/ora-04080/) |
| [ORA-04081: trigger 'ORDERS_BI' already exists](oracle/ora-04081.md) | 13 | [site](https://errorfixlab.96ssg.com/en/ora-04081/) |
| [ORA-04082: NEW or OLD references not allowed in table level triggers](oracle/ora-04082.md) | 12 | [site](https://errorfixlab.96ssg.com/en/ora-04082/) |
| [ORA-04084: cannot change NEW values for this trigger type](oracle/ora-04084.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-04084/) |
| [ORA-04088: error during execution of trigger](oracle/ora-04088.md) | 18 | [site](https://errorfixlab.96ssg.com/en/ora-04088/) |
| [ORA-04091: table is mutating, trigger/function may not see it](oracle/ora-04091.md) | 28 | [site](https://errorfixlab.96ssg.com/en/ora-04091/) |
| [ORA-04092: cannot COMMIT (or ROLLBACK) in a trigger](oracle/ora-04092.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-04092/) |
| [ORA-04095: trigger already exists on another table, cannot replace it](oracle/ora-04095.md) | 12 | [site](https://errorfixlab.96ssg.com/en/ora-04095/) |
| [ORA-04098: trigger is invalid and failed re-validation](oracle/ora-04098.md) | 29 | [site](https://errorfixlab.96ssg.com/en/ora-04098/) |
| [ORA-06502: PL/SQL: value or conversion error](oracle/ora-06502.md) | 5 | [site](https://errorfixlab.96ssg.com/en/ora-06502/) |
| [ORA-06503: PL/SQL: function returned without value](oracle/ora-06503.md) | 16 | [site](https://errorfixlab.96ssg.com/en/ora-06503/) |
| [ORA-06508: PL/SQL: could not find program unit being called](oracle/ora-06508.md) | 10 | [site](https://errorfixlab.96ssg.com/en/ora-06508/) |
| [ORA-06510: PL/SQL: unhandled user-defined exception](oracle/ora-06510.md) | 2 | [site](https://errorfixlab.96ssg.com/en/ora-06510/) |
| [ORA-06511: PL/SQL: cursor already open](oracle/ora-06511.md) | 8 | [site](https://errorfixlab.96ssg.com/en/ora-06511/) |
| [ORA-06512: at line](oracle/ora-06512.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-06512/) |
| [ORA-06530: Reference to uninitialized composite](oracle/ora-06530.md) | 6 | [site](https://errorfixlab.96ssg.com/en/ora-06530/) |
| [ORA-06531: Reference to uninitialized collection](oracle/ora-06531.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-06531/) |
| [ORA-06532: subscript outside of limit](oracle/ora-06532.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-06532/) |
| [ORA-06533: Subscript beyond count](oracle/ora-06533.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-06533/) |
| [ORA-06550: line N, column N: PL/SQL compilation error](oracle/ora-06550.md) | 30 | [site](https://errorfixlab.96ssg.com/en/ora-06550/) |
| [ORA-06592: CASE not found while executing CASE statement](oracle/ora-06592.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-06592/) |
| [ORA-08002: Sequence CURRVAL is not yet defined in this session](oracle/ora-08002.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-08002/) |
| [ORA-08004: Sequence NEXTVAL exceeds MAXVALUE and cannot be instantiated](oracle/ora-08004.md) | 9 | [site](https://errorfixlab.96ssg.com/en/ora-08004/) |
| [ORA-08177: can't serialize access for this transaction](oracle/ora-08177.md) | 23 | [site](https://errorfixlab.96ssg.com/en/ora-08177/) |
| [ORA-12154: Cannot connect to database. Cannot find alias](oracle/ora-12154.md) | 8 | [site](https://errorfixlab.96ssg.com/en/ora-12154/) |
| [ORA-12262: Cannot connect to database. Could not resolve hostname](oracle/ora-12262.md) | 1 | [site](https://errorfixlab.96ssg.com/en/ora-12262/) |
| [ORA-12545: Connect failed because target host or object does not exist](oracle/ora-12545.md) | 2 | [site](https://errorfixlab.96ssg.com/en/ora-12545/) |
| [ORA-12704: character set mismatch](oracle/ora-12704.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-12704/) |
| [ORA-12899: value too large for column (actual: n, maximum: m)](oracle/ora-12899.md) | 29 | [site](https://errorfixlab.96ssg.com/en/ora-12899/) |
| [ORA-12991: column is referenced in a multi-column constraint](oracle/ora-12991.md) | 18 | [site](https://errorfixlab.96ssg.com/en/ora-12991/) |
| [ORA-12992: cannot drop parent key column](oracle/ora-12992.md) | 13 | [site](https://errorfixlab.96ssg.com/en/ora-12992/) |
| [ORA-14400: inserted partition key does not map to any partition](oracle/ora-14400.md) | 4 | [site](https://errorfixlab.96ssg.com/en/ora-14400/) |
| [ORA-14402: updating partition key column would cause a partition change](oracle/ora-14402.md) | 25 | [site](https://errorfixlab.96ssg.com/en/ora-14402/) |
| [ORA-14450: attempt to access a transactional temp table already in use](oracle/ora-14450.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-14450/) |
| [ORA-14452: attempt to create, alter or drop an index on temporary table already in use](oracle/ora-14452.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-14452/) |
| [ORA-14551: cannot perform a DML operation inside a query](oracle/ora-14551.md) | 2 | [site](https://errorfixlab.96ssg.com/en/ora-14551/) |
| [ORA-22835: Buffer too small for CLOB to CHAR or BLOB to RAW conversion](oracle/ora-22835.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-22835/) |
| [ORA-22848: cannot use CLOB type as comparison key](oracle/ora-22848.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-22848/) |
| [ORA-22849: Type CLOB is not supported for this function or operator](oracle/ora-22849.md) | 17 | [site](https://errorfixlab.96ssg.com/en/ora-22849/) |
| [ORA-24247: network access denied by access control list (ACL)](oracle/ora-24247.md) | 24 | [site](https://errorfixlab.96ssg.com/en/ora-24247/) |
| [ORA-28000: The account is locked; login denied](oracle/ora-28000.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-28000/) |
| [ORA-28001: The account has expired. The password must be changed.](oracle/ora-28001.md) | 13 | [site](https://errorfixlab.96ssg.com/en/ora-28001/) |
| [ORA-28003: The password chosen did not meet the required complexity rules](oracle/ora-28003.md) | 17 | [site](https://errorfixlab.96ssg.com/en/ora-28003/) |
| [ORA-28007: The password cannot be reused](oracle/ora-28007.md) | 14 | [site](https://errorfixlab.96ssg.com/en/ora-28007/) |
| [ORA-29280: invalid directory object](oracle/ora-29280.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-29280/) |
| [ORA-29913: error while processing ODCIEXTTABLEOPEN routine](oracle/ora-29913.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-29913/) |
| [ORA-30483: window functions are not allowed here](oracle/ora-30483.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-30483/) |
| [ORA-30926: unable to get a stable set of rows in the source tables](oracle/ora-30926.md) | 28 | [site](https://errorfixlab.96ssg.com/en/ora-30926/) |
| [ORA-38101: Invalid column in the INSERT VALUES Clause](oracle/ora-38101.md) | 3 | [site](https://errorfixlab.96ssg.com/en/ora-38101/) |
| [ORA-38104: Columns referenced in the ON Clause cannot be updated](oracle/ora-38104.md) | 18 | [site](https://errorfixlab.96ssg.com/en/ora-38104/) |
| [ORA-38305: object not in RECYCLE BIN](oracle/ora-38305.md) | 17 | [site](https://errorfixlab.96ssg.com/en/ora-38305/) |
| [ORA-41900: missing UPDATE privilege on "OWNER"."TABLE"](oracle/ora-41900.md) | 7 | [site](https://errorfixlab.96ssg.com/en/ora-41900/) |
| [ORA-41904: Missing object privilege on "OWNER"."TABLE" to create a view](oracle/ora-41904.md) | 2 | [site](https://errorfixlab.96ssg.com/en/ora-41904/) |
| [ORA-54031: column to be dropped or modified is used in a virtual column expression](oracle/ora-54031.md) | 15 | [site](https://errorfixlab.96ssg.com/en/ora-54031/) |
| [ORA-56907: Q1: Duplicate column names are generated due to pivot values being too long or due to the absence of unique and short aliases](oracle/ora-56907.md) | 2 | [site](https://errorfixlab.96ssg.com/en/ora-56907/) |
| [ORA-61800: invalid boolean literal](oracle/ora-61800.md) | 4 | [site](https://errorfixlab.96ssg.com/en/ora-61800/) |
| [ORA-63801: each tuple should have same number of elements in a Table Value Constructor](oracle/ora-63801.md) | 2 | [site](https://errorfixlab.96ssg.com/en/ora-63801/) |
| [ORA-63803: columns must be specified with With Clause](oracle/ora-63803.md) | 2 | [site](https://errorfixlab.96ssg.com/en/ora-63803/) |
| [ORA-63814: Column names must be specified in the alias for Table Value Constructor](oracle/ora-63814.md) | 2 | [site](https://errorfixlab.96ssg.com/en/ora-63814/) |
| [ORA-63815: The number of column names must match the number of values in the Table Value Constructor](oracle/ora-63815.md) | 2 | [site](https://errorfixlab.96ssg.com/en/ora-63815/) |

## PostgreSQL (131)

| Error | Cause count | Write-up |
|---|---|---|
| [PostgreSQL 08001: could not connect to server](postgresql/pg-08001.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-08001/) |
| [PostgreSQL 08P01: bind message supplies 1 parameters, but prepared statement "" requires 0](postgresql/pg-08p01.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-08p01/) |
| [PostgreSQL error 0A000: feature not supported](postgresql/pg-0a000.md) | 4 | [site](https://errorfixlab.96ssg.com/en/pg-0a000/) |
| [PostgreSQL 0LP01: role is a member of role](postgresql/pg-0lp01.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-0lp01/) |
| [PostgreSQL 0Z002: GET STACKED DIAGNOSTICS cannot be used outside an exception handler](postgresql/pg-0z002.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-0z002/) |
| [PostgreSQL 20000: case not found](postgresql/pg-20000.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-20000/) |
| [PostgreSQL error 21000: more than one row returned by a subquery used as an expression](postgresql/pg-21000.md) | 22 | [site](https://errorfixlab.96ssg.com/en/pg-21000/) |
| [PostgreSQL 22000: range lower bound must be less than or equal to range upper bound](postgresql/pg-22000.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-22000/) |
| [PostgreSQL error 22001: value too long for type character varying](postgresql/pg-22001.md) | 27 | [site](https://errorfixlab.96ssg.com/en/pg-22001/) |
| [PostgreSQL 22003: numeric field overflow](postgresql/pg-22003.md) | 4 | [site](https://errorfixlab.96ssg.com/en/pg-22003/) |
| [PostgreSQL 22004: query string argument of EXECUTE is null](postgresql/pg-22004.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-22004/) |
| [PostgreSQL 22007: invalid input syntax for type date](postgresql/pg-22007.md) | 4 | [site](https://errorfixlab.96ssg.com/en/pg-22007/) |
| [PostgreSQL 22008: date/time field value out of range](postgresql/pg-22008.md) | 5 | [site](https://errorfixlab.96ssg.com/en/pg-22008/) |
| [PostgreSQL 22009: time zone displacement out of range](postgresql/pg-22009.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-22009/) |
| [PostgreSQL 2200H: nextval: reached maximum value of sequence](postgresql/pg-2200h.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-2200h/) |
| [PostgreSQL 2200M: could not parse XML document / invalid XML document](postgresql/pg-2200m.md) | 14 | [site](https://errorfixlab.96ssg.com/en/pg-2200m/) |
| [PostgreSQL 2200N: invalid XML content](postgresql/pg-2200n.md) | 13 | [site](https://errorfixlab.96ssg.com/en/pg-2200n/) |
| [PostgreSQL 22011: negative substring length not allowed](postgresql/pg-22011.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-22011/) |
| [PostgreSQL 22012: division by zero](postgresql/pg-22012.md) | 18 | [site](https://errorfixlab.96ssg.com/en/pg-22012/) |
| [PostgreSQL 22014: argument of ntile must be greater than zero](postgresql/pg-22014.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-22014/) |
| [PostgreSQL 2201B: invalid regular expression](postgresql/pg-2201b.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-2201b/) |
| [PostgreSQL 2201E: cannot take logarithm of zero](postgresql/pg-2201e.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-2201e/) |
| [PostgreSQL 2201F: cannot take square root of a negative number](postgresql/pg-2201f.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-2201f/) |
| [PostgreSQL 2201W: LIMIT must not be negative](postgresql/pg-2201w.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-2201w/) |
| [PostgreSQL 2201X: OFFSET must not be negative](postgresql/pg-2201x.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-2201x/) |
| [PostgreSQL 22021: invalid byte sequence for encoding "UTF8"](postgresql/pg-22021.md) | 25 | [site](https://errorfixlab.96ssg.com/en/pg-22021/) |
| [PostgreSQL 22023: cannot cast jsonb string to type numeric](postgresql/pg-22023.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-22023/) |
| [PostgreSQL 22025: LIKE pattern must not end with escape character](postgresql/pg-22025.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-22025/) |
| [PostgreSQL 22026: bit string length 3 does not match type bit(4)](postgresql/pg-22026.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-22026/) |
| [PostgreSQL 2202E: array subscript out of range](postgresql/pg-2202e.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-2202e/) |
| [PostgreSQL 22030: duplicate JSON object key value: "theme"](postgresql/pg-22030.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-22030/) |
| [PostgreSQL 22031: datetime format is not recognized](postgresql/pg-22031.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-22031/) |
| [PostgreSQL 22033: jsonpath array subscript is out of bounds](postgresql/pg-22033.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-22033/) |
| [PostgreSQL 22034: JSON path expression in JSON_VALUE must return single scalar item](postgresql/pg-22034.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-22034/) |
| [PostgreSQL 22035: no SQL/JSON item found for specified path](postgresql/pg-22035.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-22035/) |
| [PostgreSQL 22039: jsonpath wildcard array accessor can only be applied to an array](postgresql/pg-22039.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-22039/) |
| [PostgreSQL 2203A: JSON object does not contain key "coupon"](postgresql/pg-2203a.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-2203a/) |
| [PostgreSQL 2203C: jsonpath item method .keyvalue() can only be applied to an object](postgresql/pg-2203c.md) | 9 | [site](https://errorfixlab.96ssg.com/en/pg-2203c/) |
| [PostgreSQL 2203F: JSON path expression in JSON_VALUE must return single scalar item](postgresql/pg-2203f.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-2203f/) |
| [PostgreSQL 22P02: invalid input syntax for type](postgresql/pg-22p02.md) | 24 | [site](https://errorfixlab.96ssg.com/en/pg-22p02/) |
| [PostgreSQL 22P04: extra data after last expected column / missing data for column](postgresql/pg-22p04.md) | 26 | [site](https://errorfixlab.96ssg.com/en/pg-22p04/) |
| [PostgreSQL error 22P05: unsupported Unicode escape sequence / character has no equivalent in encoding](postgresql/pg-22p05.md) | 24 | [site](https://errorfixlab.96ssg.com/en/pg-22p05/) |
| [PostgreSQL error 23502: null value in column violates not-null constraint](postgresql/pg-23502.md) | 34 | [site](https://errorfixlab.96ssg.com/en/pg-23502/) |
| [PostgreSQL error 23503: violates foreign key constraint](postgresql/pg-23503.md) | 26 | [site](https://errorfixlab.96ssg.com/en/pg-23503/) |
| [PostgreSQL error 23505: duplicate key value violates unique constraint](postgresql/pg-23505.md) | 24 | [site](https://errorfixlab.96ssg.com/en/pg-23505/) |
| [PostgreSQL 23514: new row for relation "products" violates check constraint "products_price_check"](postgresql/pg-23514.md) | 20 | [site](https://errorfixlab.96ssg.com/en/pg-23514/) |
| [PostgreSQL 23P01: conflicting key value violates exclusion constraint "bookings_during_excl"](postgresql/pg-23p01.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-23p01/) |
| [PostgreSQL 24000: cursor "c" is not positioned on a row](postgresql/pg-24000.md) | 19 | [site](https://errorfixlab.96ssg.com/en/pg-24000/) |
| [PostgreSQL error 25001: active SQL transaction (cannot run inside a transaction block)](postgresql/pg-25001.md) | 4 | [site](https://errorfixlab.96ssg.com/en/pg-25001/) |
| [PostgreSQL 25006: cannot execute UPDATE in a read-only transaction](postgresql/pg-25006.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-25006/) |
| [PostgreSQL error 25P01: can only be used in transaction blocks](postgresql/pg-25p01.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-25p01/) |
| [PostgreSQL 25P02: current transaction is aborted, commands ignored until end of transaction block](postgresql/pg-25p02.md) | 20 | [site](https://errorfixlab.96ssg.com/en/pg-25p02/) |
| [PostgreSQL 25P03: terminating connection due to idle-in-transaction timeout](postgresql/pg-25p03.md) | 16 | [site](https://errorfixlab.96ssg.com/en/pg-25p03/) |
| [PostgreSQL 25P04: terminating connection due to transaction timeout](postgresql/pg-25p04.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-25p04/) |
| [PostgreSQL 26000: prepared statement does not exist](postgresql/pg-26000.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-26000/) |
| [PostgreSQL 27000: tuple to be updated was already modified by an operation triggered by the current command](postgresql/pg-27000.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-27000/) |
| [PostgreSQL 28000: no pg_hba.conf entry for host](postgresql/pg-28000.md) | 4 | [site](https://errorfixlab.96ssg.com/en/pg-28000/) |
| [PostgreSQL 28P01: password authentication failed for user](postgresql/pg-28p01.md) | 5 | [site](https://errorfixlab.96ssg.com/en/pg-28p01/) |
| [PostgreSQL error 2BP01: cannot drop because other objects depend on it](postgresql/pg-2bp01.md) | 4 | [site](https://errorfixlab.96ssg.com/en/pg-2bp01/) |
| [PostgreSQL 2D000: invalid transaction termination](postgresql/pg-2d000.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-2d000/) |
| [PostgreSQL 2F003: password or GSSAPI delegated credentials required](postgresql/pg-2f003.md) | 16 | [site](https://errorfixlab.96ssg.com/en/pg-2f003/) |
| [PostgreSQL 2F005: control reached end of function without RETURN](postgresql/pg-2f005.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-2f005/) |
| [PostgreSQL 34000: cursor does not exist](postgresql/pg-34000.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-34000/) |
| [PostgreSQL 39000: Wrong key or corrupt data (pgcrypto)](postgresql/pg-39000.md) | 20 | [site](https://errorfixlab.96ssg.com/en/pg-39000/) |
| [PostgreSQL 3B001: savepoint does not exist](postgresql/pg-3b001.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-3b001/) |
| [PostgreSQL 3D000: database "app_user" does not exist](postgresql/pg-3d000.md) | 14 | [site](https://errorfixlab.96ssg.com/en/pg-3d000/) |
| [PostgreSQL error 3F000: schema does not exist](postgresql/pg-3f000.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-3f000/) |
| [PostgreSQL 40001: could not serialize access due to concurrent update](postgresql/pg-40001.md) | 12 | [site](https://errorfixlab.96ssg.com/en/pg-40001/) |
| [PostgreSQL 40P01: deadlock detected](postgresql/pg-40p01.md) | 12 | [site](https://errorfixlab.96ssg.com/en/pg-40p01/) |
| [PostgreSQL error 42501: permission denied](postgresql/pg-42501.md) | 5 | [site](https://errorfixlab.96ssg.com/en/pg-42501/) |
| [PostgreSQL error 42601: syntax error at or near](postgresql/pg-42601.md) | 27 | [site](https://errorfixlab.96ssg.com/en/pg-42601/) |
| [PostgreSQL 42602: invalid name syntax](postgresql/pg-42602.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-42602/) |
| [PostgreSQL 42701: column "id" specified more than once](postgresql/pg-42701.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-42701/) |
| [PostgreSQL 42702: column reference "id" is ambiguous (ambiguous_column)](postgresql/pg-42702.md) | 4 | [site](https://errorfixlab.96ssg.com/en/pg-42702/) |
| [PostgreSQL error 42703: column does not exist](postgresql/pg-42703.md) | 5 | [site](https://errorfixlab.96ssg.com/en/pg-42703/) |
| [PostgreSQL 42704: type "citext" does not exist (undefined_object)](postgresql/pg-42704.md) | 13 | [site](https://errorfixlab.96ssg.com/en/pg-42704/) |
| [PostgreSQL 42710: already exists (duplicate_object)](postgresql/pg-42710.md) | 17 | [site](https://errorfixlab.96ssg.com/en/pg-42710/) |
| [PostgreSQL 42712: table name specified more than once](postgresql/pg-42712.md) | 15 | [site](https://errorfixlab.96ssg.com/en/pg-42712/) |
| [PostgreSQL 42723: function already exists with same argument types](postgresql/pg-42723.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-42723/) |
| [PostgreSQL 42725: function order_tax(integer) is not unique](postgresql/pg-42725.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-42725/) |
| [PostgreSQL 42803: column must appear in the GROUP BY clause or be used in an aggregate function](postgresql/pg-42803.md) | 19 | [site](https://errorfixlab.96ssg.com/en/pg-42803/) |
| [PostgreSQL 42804: datatype mismatch](postgresql/pg-42804.md) | 5 | [site](https://errorfixlab.96ssg.com/en/pg-42804/) |
| [PostgreSQL 42809: wrong object type (is not a procedure, is not a table)](postgresql/pg-42809.md) | 4 | [site](https://errorfixlab.96ssg.com/en/pg-42809/) |
| [PostgreSQL 42830: there is no unique constraint matching given keys for referenced table](postgresql/pg-42830.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-42830/) |
| [PostgreSQL 42846: cannot cast type integer to date](postgresql/pg-42846.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-42846/) |
| [PostgreSQL 42883: operator does not exist / function does not exist](postgresql/pg-42883.md) | 19 | [site](https://errorfixlab.96ssg.com/en/pg-42883/) |
| [PostgreSQL 428C9: cannot insert a non-DEFAULT value into column](postgresql/pg-428c9.md) | 4 | [site](https://errorfixlab.96ssg.com/en/pg-428c9/) |
| [PostgreSQL 42939: role name "pg_report_reader" is reserved](postgresql/pg-42939.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-42939/) |
| [PostgreSQL error 42P01: relation does not exist](postgresql/pg-42p01.md) | 5 | [site](https://errorfixlab.96ssg.com/en/pg-42p01/) |
| [PostgreSQL 42P02: there is no parameter $1](postgresql/pg-42p02.md) | 14 | [site](https://errorfixlab.96ssg.com/en/pg-42p02/) |
| [PostgreSQL 42P03: cursor "cur" already exists](postgresql/pg-42p03.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-42p03/) |
| [PostgreSQL 42P04: database already exists](postgresql/pg-42p04.md) | 19 | [site](https://errorfixlab.96ssg.com/en/pg-42p04/) |
| [PostgreSQL 42P05: prepared statement "get_order" already exists](postgresql/pg-42p05.md) | 15 | [site](https://errorfixlab.96ssg.com/en/pg-42p05/) |
| [PostgreSQL error 42P06: schema already exists](postgresql/pg-42p06.md) | 16 | [site](https://errorfixlab.96ssg.com/en/pg-42p06/) |
| [PostgreSQL error 42P07: relation already exists](postgresql/pg-42p07.md) | 15 | [site](https://errorfixlab.96ssg.com/en/pg-42p07/) |
| [PostgreSQL 42P08: inconsistent types deduced for parameter $1](postgresql/pg-42p08.md) | 18 | [site](https://errorfixlab.96ssg.com/en/pg-42p08/) |
| [PostgreSQL 42P09: table reference is ambiguous](postgresql/pg-42p09.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-42p09/) |
| [PostgreSQL error 42P10: there is no unique or exclusion constraint matching the ON CONFLICT specification](postgresql/pg-42p10.md) | 4 | [site](https://errorfixlab.96ssg.com/en/pg-42p10/) |
| [PostgreSQL 42P11: cannot open INSERT query as cursor](postgresql/pg-42p11.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-42p11/) |
| [PostgreSQL 42P13: cannot change return type of existing function](postgresql/pg-42p13.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-42p13/) |
| [PostgreSQL 42P15: CREATE specifies a schema (public) different from the one being created (sales)](postgresql/pg-42p15.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-42p15/) |
| [PostgreSQL 42P16: multiple primary keys for table are not allowed](postgresql/pg-42p16.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-42p16/) |
| [PostgreSQL 42P17: functions in index expression must be marked IMMUTABLE](postgresql/pg-42p17.md) | 4 | [site](https://errorfixlab.96ssg.com/en/pg-42p17/) |
| [PostgreSQL 42P18: could not determine data type of parameter $1](postgresql/pg-42p18.md) | 17 | [site](https://errorfixlab.96ssg.com/en/pg-42p18/) |
| [PostgreSQL 42P19: recursive reference to query must not appear within an outer join](postgresql/pg-42p19.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-42p19/) |
| [PostgreSQL 42P20: window functions are not allowed in WHERE](postgresql/pg-42p20.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-42p20/) |
| [PostgreSQL 42P21: collation mismatch between implicit collations](postgresql/pg-42p21.md) | 4 | [site](https://errorfixlab.96ssg.com/en/pg-42p21/) |
| [PostgreSQL 42P22: could not determine which collation to use for string comparison](postgresql/pg-42p22.md) | 4 | [site](https://errorfixlab.96ssg.com/en/pg-42p22/) |
| [PostgreSQL 44000: new row violates check option for view "open_orders"](postgresql/pg-44000.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-44000/) |
| [PostgreSQL 53200: out of shared memory](postgresql/pg-53200.md) | 21 | [site](https://errorfixlab.96ssg.com/en/pg-53200/) |
| [PostgreSQL 53300: sorry, too many clients already](postgresql/pg-53300.md) | 12 | [site](https://errorfixlab.96ssg.com/en/pg-53300/) |
| [PostgreSQL 53400: temporary file size exceeds temp_file_limit](postgresql/pg-53400.md) | 11 | [site](https://errorfixlab.96ssg.com/en/pg-53400/) |
| [PostgreSQL 54000: index row size exceeds btree maximum 2704](postgresql/pg-54000.md) | 18 | [site](https://errorfixlab.96ssg.com/en/pg-54000/) |
| [PostgreSQL 54001: stack depth limit exceeded](postgresql/pg-54001.md) | 18 | [site](https://errorfixlab.96ssg.com/en/pg-54001/) |
| [PostgreSQL 54011: tables can have at most 1600 columns](postgresql/pg-54011.md) | 25 | [site](https://errorfixlab.96ssg.com/en/pg-54011/) |
| [PostgreSQL 54023: cannot pass more than 100 arguments to a function](postgresql/pg-54023.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-54023/) |
| [PostgreSQL 55000: currval of sequence is not yet defined in this session](postgresql/pg-55000.md) | 20 | [site](https://errorfixlab.96ssg.com/en/pg-55000/) |
| [PostgreSQL 55006: database "shop" is being accessed by other users](postgresql/pg-55006.md) | 14 | [site](https://errorfixlab.96ssg.com/en/pg-55006/) |
| [PostgreSQL 55P02: parameter "shared_buffers" cannot be changed without restarting the server](postgresql/pg-55p02.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-55p02/) |
| [PostgreSQL 55P03: canceling statement due to lock timeout](postgresql/pg-55p03.md) | 5 | [site](https://errorfixlab.96ssg.com/en/pg-55p03/) |
| [PostgreSQL 55P04: unsafe use of new value "shipped" of enum type order_status](postgresql/pg-55p04.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-55p04/) |
| [PostgreSQL 57014: canceling statement due to statement timeout / user request](postgresql/pg-57014.md) | 20 | [site](https://errorfixlab.96ssg.com/en/pg-57014/) |
| [PostgreSQL 57P01: terminating connection due to administrator command](postgresql/pg-57p01.md) | 13 | [site](https://errorfixlab.96ssg.com/en/pg-57p01/) |
| [PostgreSQL 57P05: terminating connection due to idle-session timeout](postgresql/pg-57p05.md) | 16 | [site](https://errorfixlab.96ssg.com/en/pg-57p05/) |
| [PostgreSQL 58P01: could not open file for reading: No such file or directory](postgresql/pg-58p01.md) | 2 | [site](https://errorfixlab.96ssg.com/en/pg-58p01/) |
| [PostgreSQL HV00D: invalid option "database"](postgresql/pg-hv00d.md) | 20 | [site](https://errorfixlab.96ssg.com/en/pg-hv00d/) |
| [PostgreSQL P0001: raise_exception (RAISE EXCEPTION)](postgresql/pg-p0001.md) | 15 | [site](https://errorfixlab.96ssg.com/en/pg-p0001/) |
| [PostgreSQL P0002: query returned no rows](postgresql/pg-p0002.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-p0002/) |
| [PostgreSQL P0003: query returned more than one row](postgresql/pg-p0003.md) | 3 | [site](https://errorfixlab.96ssg.com/en/pg-p0003/) |
| [PostgreSQL P0004: assertion failed](postgresql/pg-p0004.md) | 22 | [site](https://errorfixlab.96ssg.com/en/pg-p0004/) |
| [PostgreSQL XX000: tuple concurrently updated](postgresql/pg-xx000.md) | 12 | [site](https://errorfixlab.96ssg.com/en/pg-xx000/) |

## MySQL (122)

| Error | Cause count | Write-up |
|---|---|---|
| [MySQL ERROR 1007 (HY000): Can't create database 'shop'; database exists](mysql/mysql-1007.md) | 12 | [site](https://errorfixlab.96ssg.com/en/mysql-1007/) |
| [MySQL ERROR 1008 (HY000): Can't drop database; database doesn't exist](mysql/mysql-1008.md) | 13 | [site](https://errorfixlab.96ssg.com/en/mysql-1008/) |
| [MySQL ERROR 1040 (08004): Too many connections](mysql/mysql-1040.md) | 6 | [site](https://errorfixlab.96ssg.com/en/mysql-1040/) |
| [MySQL ERROR 1044 (42000): Access denied for user 'lab_b'@'%' to database 'shop'](mysql/mysql-1044.md) | 4 | [site](https://errorfixlab.96ssg.com/en/mysql-1044/) |
| [MySQL ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)](mysql/mysql-1045.md) | 28 | [site](https://errorfixlab.96ssg.com/en/mysql-1045/) |
| [MySQL ERROR 1046 (3D000): No database selected](mysql/mysql-1046.md) | 22 | [site](https://errorfixlab.96ssg.com/en/mysql-1046/) |
| [MySQL ERROR 1048 (23000): Column cannot be null](mysql/mysql-1048.md) | 28 | [site](https://errorfixlab.96ssg.com/en/mysql-1048/) |
| [MySQL ERROR 1049 (42000): Unknown database](mysql/mysql-1049.md) | 4 | [site](https://errorfixlab.96ssg.com/en/mysql-1049/) |
| [MySQL ERROR 1050 (42S01): Table already exists](mysql/mysql-1050.md) | 4 | [site](https://errorfixlab.96ssg.com/en/mysql-1050/) |
| [MySQL ERROR 1051 (42S02): Unknown table](mysql/mysql-1051.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1051/) |
| [MySQL ERROR 1052 (23000): Column 'id' in field list is ambiguous](mysql/mysql-1052.md) | 20 | [site](https://errorfixlab.96ssg.com/en/mysql-1052/) |
| [MySQL ERROR 1054 (42S22): Unknown column](mysql/mysql-1054.md) | 27 | [site](https://errorfixlab.96ssg.com/en/mysql-1054/) |
| [MySQL ERROR 1055 (42000): Expression is not in GROUP BY clause and contains nonaggregated column](mysql/mysql-1055.md) | 26 | [site](https://errorfixlab.96ssg.com/en/mysql-1055/) |
| [MySQL ERROR 1059 (42000): Identifier name is too long](mysql/mysql-1059.md) | 12 | [site](https://errorfixlab.96ssg.com/en/mysql-1059/) |
| [MySQL ERROR 1060 (42S21): Duplicate column name 'phone'](mysql/mysql-1060.md) | 19 | [site](https://errorfixlab.96ssg.com/en/mysql-1060/) |
| [MySQL ERROR 1061 (42000): Duplicate key name 'idx_orders_customer'](mysql/mysql-1061.md) | 15 | [site](https://errorfixlab.96ssg.com/en/mysql-1061/) |
| [MySQL ERROR 1062 (23000): Duplicate entry for key](mysql/mysql-1062.md) | 19 | [site](https://errorfixlab.96ssg.com/en/mysql-1062/) |
| [MySQL ERROR 1063 (42000): Incorrect column specifier for column 'order_no'](mysql/mysql-1063.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1063/) |
| [MySQL ERROR 1064 (42000): You have an error in your SQL syntax](mysql/mysql-1064.md) | 33 | [site](https://errorfixlab.96ssg.com/en/mysql-1064/) |
| [MySQL ERROR 1066 (42000): Not unique table/alias](mysql/mysql-1066.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1066/) |
| [MySQL ERROR 1067 (42000): Invalid default value](mysql/mysql-1067.md) | 23 | [site](https://errorfixlab.96ssg.com/en/mysql-1067/) |
| [MySQL ERROR 1068 (42000): Multiple primary key defined](mysql/mysql-1068.md) | 19 | [site](https://errorfixlab.96ssg.com/en/mysql-1068/) |
| [MySQL ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes](mysql/mysql-1071.md) | 21 | [site](https://errorfixlab.96ssg.com/en/mysql-1071/) |
| [MySQL ERROR 1072 (42000): Key column 'customer_id' doesn't exist in table](mysql/mysql-1072.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1072/) |
| [MySQL ERROR 1074 (42000): Column length too big for column 'body' (max = 16383); use BLOB or TEXT instead](mysql/mysql-1074.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1074/) |
| [MySQL ERROR 1075 (42000): Incorrect table definition; there can be only one auto column and it must be defined as a key](mysql/mysql-1075.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1075/) |
| [MySQL ERROR 1091 (42000): Can't DROP 'fax'; check that column/key exists](mysql/mysql-1091.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1091/) |
| [MySQL ERROR 1093 (HY000): You can't specify target table for update in FROM clause](mysql/mysql-1093.md) | 4 | [site](https://errorfixlab.96ssg.com/en/mysql-1093/) |
| [MySQL ERROR 1100 (HY000): Table 'customers' was not locked with LOCK TABLES](mysql/mysql-1100.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1100/) |
| [MySQL ERROR 1101 (42000): BLOB, TEXT, GEOMETRY or JSON column can't have a default value](mysql/mysql-1101.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1101/) |
| [MySQL ERROR 1111 (HY000): Invalid use of group function](mysql/mysql-1111.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1111/) |
| [MySQL ERROR 1114 (HY000): The table 'sess_cache' is full](mysql/mysql-1114.md) | 6 | [site](https://errorfixlab.96ssg.com/en/mysql-1114/) |
| [MySQL ERROR 1118 (42000): Row size too large](mysql/mysql-1118.md) | 4 | [site](https://errorfixlab.96ssg.com/en/mysql-1118/) |
| [MySQL ERROR 1136 (21S01): Column count doesn't match value count at row 1](mysql/mysql-1136.md) | 4 | [site](https://errorfixlab.96ssg.com/en/mysql-1136/) |
| [MySQL ERROR 1137 (HY000): Can't reopen table](mysql/mysql-1137.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1137/) |
| [MySQL ERROR 1138 (22004): Invalid use of NULL value](mysql/mysql-1138.md) | 13 | [site](https://errorfixlab.96ssg.com/en/mysql-1138/) |
| [MySQL ERROR 1140 (42000): In aggregated query without GROUP BY, expression contains nonaggregated column](mysql/mysql-1140.md) | 18 | [site](https://errorfixlab.96ssg.com/en/mysql-1140/) |
| [MySQL ERROR 1142 (42000): command denied to user for table](mysql/mysql-1142.md) | 4 | [site](https://errorfixlab.96ssg.com/en/mysql-1142/) |
| [MySQL ERROR 1143 (42000): command denied to user for column](mysql/mysql-1143.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1143/) |
| [MySQL ERROR 1146 (42S02): Table doesn't exist](mysql/mysql-1146.md) | 22 | [site](https://errorfixlab.96ssg.com/en/mysql-1146/) |
| [MySQL ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes](mysql/mysql-1153.md) | 13 | [site](https://errorfixlab.96ssg.com/en/mysql-1153/) |
| [MySQL ERROR 1166 (42000): Incorrect column name](mysql/mysql-1166.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1166/) |
| [MySQL ERROR 1170 (42000): BLOB/TEXT column used in key specification without a key length](mysql/mysql-1170.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1170/) |
| [MySQL ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL](mysql/mysql-1171.md) | 12 | [site](https://errorfixlab.96ssg.com/en/mysql-1171/) |
| [MySQL ERROR 1172 (42000): Result consisted of more than one row](mysql/mysql-1172.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1172/) |
| [MySQL ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column](mysql/mysql-1175.md) | 23 | [site](https://errorfixlab.96ssg.com/en/mysql-1175/) |
| [MySQL ERROR 1176 (42000): Key 'idx_cust' doesn't exist in table 'orders'](mysql/mysql-1176.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1176/) |
| [MySQL ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list](mysql/mysql-1191.md) | 14 | [site](https://errorfixlab.96ssg.com/en/mysql-1191/) |
| [MySQL ERROR 1193 (HY000): Unknown system variable](mysql/mysql-1193.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1193/) |
| [MySQL ERROR 1203 (42000): User already has more than 'max_user_connections' active connections](mysql/mysql-1203.md) | 8 | [site](https://errorfixlab.96ssg.com/en/mysql-1203/) |
| [MySQL ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction](mysql/mysql-1205.md) | 18 | [site](https://errorfixlab.96ssg.com/en/mysql-1205/) |
| [MySQL ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction](mysql/mysql-1213.md) | 13 | [site](https://errorfixlab.96ssg.com/en/mysql-1213/) |
| [MySQL ERROR 1215 (HY000): Cannot add foreign key constraint](mysql/mysql-1215.md) | 13 | [site](https://errorfixlab.96ssg.com/en/mysql-1215/) |
| [MySQL ERROR 1222 (21000): The used SELECT statements have a different number of columns](mysql/mysql-1222.md) | 13 | [site](https://errorfixlab.96ssg.com/en/mysql-1222/) |
| [MySQL ERROR 1226 (42000): User has exceeded the 'max_user_connections' resource](mysql/mysql-1226.md) | 8 | [site](https://errorfixlab.96ssg.com/en/mysql-1226/) |
| [MySQL ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SET_ANY_DEFINER privilege(s) for this operation](mysql/mysql-1227.md) | 22 | [site](https://errorfixlab.96ssg.com/en/mysql-1227/) |
| [MySQL ERROR 1229 (HY000): Variable is a GLOBAL variable and should be set with SET GLOBAL](mysql/mysql-1229.md) | 14 | [site](https://errorfixlab.96ssg.com/en/mysql-1229/) |
| [MySQL ERROR 1231 (42000): Variable 'sql_mode' can't be set to the value of 'NO_AUTO_CREATE_USER'](mysql/mysql-1231.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1231/) |
| [MySQL ERROR 1235 (42000): This version of MySQL doesn't yet support 'LIMIT & IN/ALL/ANY/SOME subquery'](mysql/mysql-1235.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1235/) |
| [MySQL ERROR 1238 (HY000): Variable 'innodb_log_file_size' is a read only variable](mysql/mysql-1238.md) | 9 | [site](https://errorfixlab.96ssg.com/en/mysql-1238/) |
| [MySQL ERROR 1241 (21000): Operand should contain 1 column(s)](mysql/mysql-1241.md) | 22 | [site](https://errorfixlab.96ssg.com/en/mysql-1241/) |
| [MySQL ERROR 1242 (21000): Subquery returns more than 1 row](mysql/mysql-1242.md) | 20 | [site](https://errorfixlab.96ssg.com/en/mysql-1242/) |
| [MySQL ERROR 1248 (42000): Every derived table must have its own alias](mysql/mysql-1248.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1248/) |
| [MySQL ERROR 1253 (42000): COLLATION is not valid for CHARACTER SET](mysql/mysql-1253.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1253/) |
| [MySQL ERROR 1264 (22003): Out of range value for column](mysql/mysql-1264.md) | 17 | [site](https://errorfixlab.96ssg.com/en/mysql-1264/) |
| [MySQL ERROR 1265 (01000): Data truncated for column](mysql/mysql-1265.md) | 22 | [site](https://errorfixlab.96ssg.com/en/mysql-1265/) |
| [MySQL ERROR 1267 (HY000): Illegal mix of collations for operation '='](mysql/mysql-1267.md) | 10 | [site](https://errorfixlab.96ssg.com/en/mysql-1267/) |
| [MySQL ERROR 1270 (HY000): Illegal mix of collations for operation ' IN '](mysql/mysql-1270.md) | 10 | [site](https://errorfixlab.96ssg.com/en/mysql-1270/) |
| [MySQL ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'](mysql/mysql-1271.md) | 18 | [site](https://errorfixlab.96ssg.com/en/mysql-1271/) |
| [MySQL ERROR 1273 (HY000): Unknown collation: 'utf8mb4_uca1400_ai_ci'](mysql/mysql-1273.md) | 14 | [site](https://errorfixlab.96ssg.com/en/mysql-1273/) |
| [MySQL ERROR 1290 (HY000): The MySQL server is running with the --secure-file-priv option](mysql/mysql-1290.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1290/) |
| [MySQL ERROR 1292 (22007): Incorrect date value / Incorrect datetime value](mysql/mysql-1292.md) | 13 | [site](https://errorfixlab.96ssg.com/en/mysql-1292/) |
| [MySQL ERROR 1298 (HY000): Unknown or incorrect time zone](mysql/mysql-1298.md) | 17 | [site](https://errorfixlab.96ssg.com/en/mysql-1298/) |
| [MySQL ERROR 1304 (42000): PROCEDURE already exists](mysql/mysql-1304.md) | 5 | [site](https://errorfixlab.96ssg.com/en/mysql-1304/) |
| [MySQL ERROR 1305 (42000): FUNCTION lab_a.addtax does not exist](mysql/mysql-1305.md) | 19 | [site](https://errorfixlab.96ssg.com/en/mysql-1305/) |
| [MySQL ERROR 1318 (42000): Incorrect number of arguments for PROCEDURE; expected 2, got 1](mysql/mysql-1318.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1318/) |
| [MySQL ERROR 1329 (02000): No data - zero rows fetched, selected, or processed](mysql/mysql-1329.md) | 12 | [site](https://errorfixlab.96ssg.com/en/mysql-1329/) |
| [MySQL ERROR 1356 (HY000): View 'lab_a.customer_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them](mysql/mysql-1356.md) | 16 | [site](https://errorfixlab.96ssg.com/en/mysql-1356/) |
| [MySQL ERROR 1359 (HY000): Trigger already exists](mysql/mysql-1359.md) | 9 | [site](https://errorfixlab.96ssg.com/en/mysql-1359/) |
| [MySQL ERROR 1364 (HY000): Field doesn't have a default value](mysql/mysql-1364.md) | 28 | [site](https://errorfixlab.96ssg.com/en/mysql-1364/) |
| [MySQL ERROR 1365 (22012): Division by 0](mysql/mysql-1365.md) | 18 | [site](https://errorfixlab.96ssg.com/en/mysql-1365/) |
| [MySQL ERROR 1366 (HY000): Incorrect integer, decimal or string value for column](mysql/mysql-1366.md) | 17 | [site](https://errorfixlab.96ssg.com/en/mysql-1366/) |
| [MySQL ERROR 1370 (42000): execute command denied to user for routine](mysql/mysql-1370.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1370/) |
| [MySQL ERROR 1396 (HY000): Operation CREATE USER failed for 'app'@'%'](mysql/mysql-1396.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1396/) |
| [MySQL ERROR 1406 (22001): Data too long for column](mysql/mysql-1406.md) | 17 | [site](https://errorfixlab.96ssg.com/en/mysql-1406/) |
| [MySQL ERROR 1410 (42000): You are not allowed to create a user with GRANT](mysql/mysql-1410.md) | 18 | [site](https://errorfixlab.96ssg.com/en/mysql-1410/) |
| [MySQL ERROR 1411 (HY000): Incorrect datetime value for function str_to_date](mysql/mysql-1411.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1411/) |
| [MySQL ERROR 1418 (HY000): This function has none of DETERMINISTIC, NO SQL, or READS SQL DATA in its declaration and binary logging is enabled](mysql/mysql-1418.md) | 7 | [site](https://errorfixlab.96ssg.com/en/mysql-1418/) |
| [MySQL ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled](mysql/mysql-1419.md) | 11 | [site](https://errorfixlab.96ssg.com/en/mysql-1419/) |
| [MySQL ERROR 1442 (HY000): Can't update table in stored function/trigger because it is already used by statement](mysql/mysql-1442.md) | 9 | [site](https://errorfixlab.96ssg.com/en/mysql-1442/) |
| [MySQL ERROR 1449 (HY000): The user specified as a definer does not exist](mysql/mysql-1449.md) | 18 | [site](https://errorfixlab.96ssg.com/en/mysql-1449/) |
| [MySQL ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails](mysql/mysql-1451.md) | 12 | [site](https://errorfixlab.96ssg.com/en/mysql-1451/) |
| [MySQL ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails](mysql/mysql-1452.md) | 35 | [site](https://errorfixlab.96ssg.com/en/mysql-1452/) |
| [MySQL ERROR 1503 (HY000): A PRIMARY KEY must include all columns in the table's partitioning function](mysql/mysql-1503.md) | 12 | [site](https://errorfixlab.96ssg.com/en/mysql-1503/) |
| [MySQL ERROR 1506 (HY000): Foreign keys are not yet supported in conjunction with partitioning](mysql/mysql-1506.md) | 10 | [site](https://errorfixlab.96ssg.com/en/mysql-1506/) |
| [MySQL ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded](mysql/mysql-1524.md) | 17 | [site](https://errorfixlab.96ssg.com/en/mysql-1524/) |
| [MySQL ERROR 1525 (HY000): Incorrect DATE value](mysql/mysql-1525.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1525/) |
| [MySQL ERROR 1526 (HY000): Table has no partition for value](mysql/mysql-1526.md) | 11 | [site](https://errorfixlab.96ssg.com/en/mysql-1526/) |
| [MySQL ERROR 1553 (HY000): Cannot drop index: needed in a foreign key constraint](mysql/mysql-1553.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1553/) |
| [MySQL ERROR 1582 (42000): Incorrect parameter count in the call to native function](mysql/mysql-1582.md) | 20 | [site](https://errorfixlab.96ssg.com/en/mysql-1582/) |
| [MySQL ERROR 1630 (42000): FUNCTION does not exist. Check the 'Function Name Parsing and Resolution' section](mysql/mysql-1630.md) | 15 | [site](https://errorfixlab.96ssg.com/en/mysql-1630/) |
| [MySQL ERROR 1644 (45000): SIGNAL from a trigger or procedure](mysql/mysql-1644.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1644/) |
| [MySQL ERROR 1690 (22003): BIGINT UNSIGNED value is out of range](mysql/mysql-1690.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1690/) |
| [MySQL ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint](mysql/mysql-1701.md) | 14 | [site](https://errorfixlab.96ssg.com/en/mysql-1701/) |
| [MySQL ERROR 1819 (HY000): Your password does not satisfy the current policy requirements](mysql/mysql-1819.md) | 21 | [site](https://errorfixlab.96ssg.com/en/mysql-1819/) |
| [MySQL ERROR 1820 (HY000): You must reset your password using ALTER USER statement before executing this statement.](mysql/mysql-1820.md) | 12 | [site](https://errorfixlab.96ssg.com/en/mysql-1820/) |
| [MySQL ERROR 1822 (HY000): Failed to add the foreign key constraint. Missing index](mysql/mysql-1822.md) | 12 | [site](https://errorfixlab.96ssg.com/en/mysql-1822/) |
| [MySQL ERROR 1824 (HY000): Failed to open the referenced table](mysql/mysql-1824.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-1824/) |
| [MySQL ERROR 1826 (HY000): Duplicate foreign key constraint name](mysql/mysql-1826.md) | 7 | [site](https://errorfixlab.96ssg.com/en/mysql-1826/) |
| [MySQL ERROR 1829 (HY000): Cannot drop column 'id': needed in a foreign key constraint 'fk_orders_customer' of table 'orders'](mysql/mysql-1829.md) | 12 | [site](https://errorfixlab.96ssg.com/en/mysql-1829/) |
| [MySQL ERROR 1832 (HY000): Cannot change column 'customer_id': used in a foreign key constraint](mysql/mysql-1832.md) | 13 | [site](https://errorfixlab.96ssg.com/en/mysql-1832/) |
| [MySQL ERROR 1833 (HY000): Cannot change column 'id': used in a foreign key constraint](mysql/mysql-1833.md) | 11 | [site](https://errorfixlab.96ssg.com/en/mysql-1833/) |
| [MySQL ERROR 3024 (HY000): Query execution was interrupted, maximum statement execution time exceeded](mysql/mysql-3024.md) | 14 | [site](https://errorfixlab.96ssg.com/en/mysql-3024/) |
| [MySQL ERROR 3065 (HY000): Expression of ORDER BY clause is not in SELECT list; incompatible with DISTINCT](mysql/mysql-3065.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-3065/) |
| [MySQL ERROR 3118 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is locked.](mysql/mysql-3118.md) | 13 | [site](https://errorfixlab.96ssg.com/en/mysql-3118/) |
| [MySQL ERROR 3140 (22032): Invalid JSON text in value for column](mysql/mysql-3140.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-3140/) |
| [MySQL ERROR 3730 (HY000): Cannot drop table referenced by a foreign key constraint](mysql/mysql-3730.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-3730/) |
| [MySQL ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column](mysql/mysql-3734.md) | 21 | [site](https://errorfixlab.96ssg.com/en/mysql-3734/) |
| [MySQL ERROR 3780 (HY000): Referencing column and referenced column in foreign key constraint are incompatible](mysql/mysql-3780.md) | 14 | [site](https://errorfixlab.96ssg.com/en/mysql-3780/) |
| [MySQL ERROR 3819 (HY000): Check constraint is violated](mysql/mysql-3819.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-3819/) |
| [MySQL ERROR 3955 (HY000): Account is blocked due to consecutive failed logins](mysql/mysql-3955.md) | 13 | [site](https://errorfixlab.96ssg.com/en/mysql-3955/) |
| [MySQL ERROR 6125 (HY000): Failed to add the foreign key constraint. Missing unique key](mysql/mysql-6125.md) | 3 | [site](https://errorfixlab.96ssg.com/en/mysql-6125/) |

## How to use a script

Each file lists the steps as `-- [n] <step> · run as <user>`. Run each step in its own session as that user (`system`/`postgres`/`root` = admin; `lab_a`, `lab_b` = ordinary users created fresh). Concurrent (lock/deadlock) cases name sessions A and B.

## License

Scripts: MIT. Generated from the ErrorFixLab data set; this repository is updated automatically when pages are re-verified.
