# expense-splitter

 expenses.db
CREATE TABLE friends (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    phone TEXT,
    email TEXT
);

CREATE TABLE expenses (
    id INTEGER PRIMARY KEY,
    description TEXT NOT NULL,
    amount DECIMAL(10,2),
    paid_by INTEGER,
    expense_date DATE,
    FOREIGN KEY (paid_by) REFERENCES friends(id)
);

CREATE TABLE shares (
    expense_id INTEGER,
    friend_id INTEGER,
    share_amount DECIMAL(10,2),
    PRIMARY KEY (expense_id, friend_id)
);

-- Who owes whom?
SELECT 
    p.name as paid_by,
    f.name as owes_to,
    SUM(s.share_amount) as amount
FROM shares s
JOIN expenses e ON s.expense_id = e.id
JOIN friends p ON e.paid_by = p.id
JOIN friends f ON s.friend_id = f.id
WHERE p.id != f.id
GROUP BY p.name, f.name;
