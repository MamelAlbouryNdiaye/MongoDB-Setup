# MongoDB-Setup

For this Lab, I only use the readme for explanation.
 

## Steps

### 1. Create a MongoDB Atlas Account  
1. I go to [MongoDB Atlas](https://www.mongodb.com/atlas).  
2. I log in because i already have one.  

---

### 2. I create a MongoDB Cluster  
1. From the **MongoDB Atlas Dashboard**, i clicked  **Build a Database**.  
2. I Choose the free **Shared Cluster** the plan (M0).  
3. I Selected a cloud provider AWS and my region .  
4. Clicked **Create Cluster**.  

---

### 3. Add a Database User  
1. I go to **Database Access**.  
2. Clicked **Add New Database User**.  
3. Enter a **Username** and **Password**.  
4. Assign roles  `Read and Write`.  
5. Saved the user.  

---

### 4. Configure Network Access  
1. I go to **Network Access**.  
2. Clicked **Add IP Address**.  
   - I added only my current IP address.  

---

### 5. Load Sample Data  
1. In my cluster, i clicked **Browse Collections**.  
2. Clicked **Load Sample Dataset**.  
3. Atlas will load several collections (movies, travel, etc.).  

---

### 6. Get the Connection String  
1. In my cluster, i clicked **Connect**.  
2. Selected **Connect your application**.  
3. Copied the connection URI : 

```
mongodb+srv://mamelaly92:test911@cluster0.zuozxdg.mongodb.net/?retryWrites=true&w=majority&appName=Cluster0';

```

4. I already replace `<username>` and `<password>` with my credentials.  

---

### 7. Install MongoDB Compass  
1. Downloaded MongoDB Compass from [here](https://www.mongodb.com/try/download/compass).  
2. Installed it for my system.  

---

### 8. Connect with MongoDB Compass  
1. Opened **MongoDB Compass**.  
2. I paste the connection string into the **Connection String** field.  
3. Clicked **Connect**.  
4. Now i can so far visually explore my databases and collections.  

---

## Useful Resources  
- [Official MongoDB Atlas Documentation](https://www.mongodb.com/docs/atlas/)  
- [Download MongoDB Compass](https://www.mongodb.com/try/download/compass)  
