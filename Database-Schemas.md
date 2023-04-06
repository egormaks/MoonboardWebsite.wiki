```sql
CREATE TABLE moonboard_routes (
    name text,
    grade text,
    board_angle text,
    moonboard_year integer,
    setter text,
    start_holds text[],
    middle_holds text[],
    end_holds text[],
    rules text,
    is_benchmark boolean
);

CREATE TABLE user_completed_problems (
    user_id INTEGER REFERENCES users(user_id),
    route_id INTEGER REFERENCES moonboard_routes(route_id),
    completed_on TIMESTAMP,
    video_url VARCHAR,
    user_grade INTEGER,
    PRIMARY KEY (user_id, route_id)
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
    id uuid PRIMARY KEY,
    auth0_id text UNIQUE,
    email text,
    name text,
);