# Online market

Browse devices, filter the catalog by brand or category and inspect a product. The administrator view manages the catalog. React talks to an Express API backed by Sequelize and PostgreSQL.

## Local setup

1. Create a local PostgreSQL database named `market`.
2. In `server`, copy `.env.example` to `.env`, set database credentials and a private `SECRET_KEY`, then run `npm ci` and `npm run dev`.
3. In `client`, copy `.env.example` to `.env`, run `npm ci` and start the interface with `npm start`.

## Screenshots

### Main Page
![Preview](https://github.com/JusthackOne/Simple-Online-Market/assets/65730026/2fe048a5-09e5-4eb7-a31c-7547f7fc134a)
### Admin Panel
![Preview](https://github.com/JusthackOne/Simple-Online-Market/assets/65730026/1f448f29-47ff-487b-94d3-54ab98c95843)
### Login Page
![Preview](https://github.com/JusthackOne/Simple-Online-Market/assets/65730026/d1a31295-281a-4f3f-a116-007f1b790639)
