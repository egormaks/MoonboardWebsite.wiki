```sql
CREATE TABLE moonboard_routes (
    id SERIAL PRIMARY KEY,
    name TEXT,
    grade TEXT,
    board_angle INTEGER,
    moonboard_year INTEGER,
    setter TEXT,
    start_holds TEXT[],
    middle_holds TEXT[],
    end_holds TEXT[],
    rules TEXT,
    is_benchmark BOOLEAN
);

CREATE TABLE user_completed_problems (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    route_id INTEGER REFERENCES moonboard_routes(id),
    completed_on TIMESTAMP,
    video_url VARCHAR,
    user_grade TEXT
);

CREATE TABLE user_lists (
    id SERIAL PRIMARY KEY,
    user_id integer REFERENCES users(id),
    name text
);

CREATE TABLE user_list_routes (
    user_list_id integer REFERENCES user_lists(id),
    moonboard_route_id integer REFERENCES moonboard_routes(id),
    PRIMARY KEY (user_list_id, moonboard_route_id)
);

CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    auth0_id text UNIQUE,
    email text,
    name text
);