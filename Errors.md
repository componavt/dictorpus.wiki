* The error "[Illuminate\Database\QueryException]
SQLSTATE[42000]: Syntax error or access violation: 1142 REFERENCES command denied to user 'vepkar'@'localhost' for table ..." occurred during migration. It means that your user has not privileges for reference rights. Add them:
GRANT REFERENCES ON vepkar.* TO 'vepkar'@'localhost';