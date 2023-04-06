```sql
CREATE TABLE moonboard_routes (
    id SERIAL PRIMARY KEY,
    name text,
    grade text,
    board_angle integer,
    moonboard_year integer,
    setter text,
    start_holds text[],
    middle_holds text[],
    end_holds text[],
    rules text,
    is_benchmark boolean
);

CREATE TABLE user_completed_problems (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    route_id INTEGER REFERENCES moonboard_routes(id),
    completed_on TIMESTAMP,
    video_url VARCHAR,
    user_grade INTEGER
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