# YelpCamp

YelpCamp is a web application that allows users to share and review campgrounds. Users can register, log in, add new campgrounds with images and maps, and leave reviews on existing campgrounds. It's built as a full-stack web app using Node.js, Express, MongoDB, and EJS templating.

## Features

- **User Authentication**: Register and log in using Passport.js for secure user sessions.
- **Campground Management**: Add, edit, and delete campgrounds with descriptions, prices, locations, and images.
- **Image Uploads**: Upload campground images to Cloudinary for cloud storage.
- **Interactive Maps**: Integrated Mapbox for displaying campground locations on maps.
- **Reviews**: Leave and manage reviews on campgrounds.
- **Flash Messages**: User-friendly notifications for actions like successful updates or errors.
- **Security**: Helmet for security headers, MongoDB sanitization, and input validation with Joi.
- **Responsive Design**: Styled with Bootstrap for mobile-friendly UI.

## Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose ODM
- **Frontend**: EJS templating engine, Bootstrap CSS, JavaScript
- **Authentication**: Passport.js with local strategy
- **Image Storage**: Cloudinary
- **Maps**: Mapbox SDK
- **Session Management**: Express-session with MongoDB store
- **Other Libraries**: Multer for file uploads, Connect-flash for messages, Method-override for PUT/DELETE requests

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/yelpcamp.git
   cd yelpcamp
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Set up environment variables**:
   Create a `.env` file in the root directory with the following variables:
   ```
   DB_URL=mongodb://127.0.0.1:27017/yelp-camp  # or your MongoDB Atlas URL
   SECRET=your_secret_key_here
   CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
   CLOUDINARY_KEY=your_cloudinary_key
   CLOUDINARY_SECRET=your_cloudinary_secret
   MAPBOX_TOKEN=your_mapbox_token
   ```

4. **Start MongoDB**:
   Ensure MongoDB is running locally or use a cloud service like MongoDB Atlas.

5. **Seed the database** (optional):
   Run the seed script to populate the database with sample data:
   ```bash
   node seeds/index.js
   ```

6. **Start the application**:
   ```bash
   nodemon app.js
   ```
   Or use Node.js directly:
   ```bash
   node app.js
   ```

7. **Access the app**:
   Open your browser and go to `http://localhost:3000` (or the port specified in app.js).

## Usage

- **Register/Login**: Create an account or log in to access full features.
- **View Campgrounds**: Browse the list of campgrounds on the home page.
- **Add a Campground**: Click "Add Campground" to create a new entry with images and location.
- **Leave Reviews**: On a campground's show page, add reviews and ratings.
- **Edit/Delete**: As the owner, manage your campgrounds and reviews.

## Project Structure

- `app.js`: Main application file with Express setup.
- `models/`: Mongoose schemas for User, Campground, and Review.
- `routes/`: Route handlers for users, campgrounds, and reviews.
- `controllers/`: Business logic for routes.
- `views/`: EJS templates for rendering pages.
- `public/`: Static assets like CSS, JS, and images.
- `seeds/`: Scripts for seeding the database.
- `utils/`: Utility functions like error handling.
- `middleware.js`: Custom middleware for authentication and validation.

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request with your changes. Ensure code follows the existing style and includes tests if applicable.

## License

This project is licensed under the ISC License.