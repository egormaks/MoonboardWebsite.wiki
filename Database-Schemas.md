
Moonboard_Routes
(ROUTE_NAME (VARCHAR), V_GRADE (SMALL_INT), FONT_GRADE (VARCHAR), MB_YEAR (SMALL_INT), HOLDS (VARCHAR[]))

CREATE TABLE moonboard_routes (
  route_name PRIMARY KEY,
  v_grade SMALL_INT,
  font_grade VARCHAR,
  MB_YEAR SMALL_INT,
  HOLDS (VARCHAR[])
);               

User_Statistics
(USER_ID (VARCHAR)