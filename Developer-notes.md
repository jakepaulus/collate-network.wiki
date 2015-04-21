### Known issues that prevent the use of databases other than MySQL (or forks):
 * install.php specifies database engine for tables rather than check to see what engines are available and/or verify support for transactions somehow.
 * we call rowCount() in the PDO API for SELECT queries. These would need to be replaced by additional "select count(*) ..." queries.

### Known issues that might make this application not work properly on Windows:
 * install.php checks for PHP 5.1. On Windows, inet_pton() and inet_ntop() weren't added until 5.3 in the Windows build of PHP