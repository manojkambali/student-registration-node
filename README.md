# Student Registration App

A simple student registration application built with Node.js, Express, and vanilla HTML/CSS/JavaScript.

## Features

- Register new students with details like name, USN, email, department, and semester
- View all registered students in a table format
- Delete student records
- Responsive design with modern UI

## Tech Stack

- **Backend**: Node.js, Express.js
- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Styling**: Custom CSS with modern design

## Project Structure

```
student-registration-node/
├── src/
│   ├── static/
│   │   ├── index.html      # Main HTML file
│   │   ├── styles.css      # CSS styles
│   │   └── app.js          # Frontend JavaScript
│   └── index.js            # Express server
├── package.json
└── README.md
```

## Setup and Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/manojkambali/student-registration-node.git
   cd student-registration-node
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the server:
   ```bash
   npm start
   ```

4. Open your browser and navigate to:
   ```
   http://localhost:3000
   ```

## API Endpoints

- `GET /` - Serve the main application
- `GET /api/students` - Get all students
- `POST /api/students` - Add a new student
- `DELETE /api/students/:id` - Delete a student by ID

## Usage

1. Fill in the student registration form with:
   - Full Name
   - USN/Roll Number
   - College Email
   - Department
   - Semester

2. Click "Save Student" to add the student to the database

3. View all registered students in the table below the form

4. Use the "Delete" button to remove students from the list

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is open source and available under the [MIT License](LICENSE).