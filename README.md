# E-waste-Prototype

1) Distance(Haversine): makes the nearest work
```java
public static double distanceKm(double lat1, double lon1, double lat2, double lon2) {
    final double R = 6371.0; // Earth radius in km
    double dLat = Math.toRadians(lat2 - lat1);
    double dLon = Math.toRadians(lon2 - lon1);
    double a = Math.sin(dLat / 2) * Math.sin(dLat / 2)
             + Math.cos(Math.toRadians(lat1)) * Math.cos(Math.toRadians(lat2))
             * Math.sin(dLon / 2) * Math.sin(dLon / 2);
    return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
}
```
2) Nearest Facility Search: SQL filters by category, active status and capacity, then Java sorts by distance
```java
public List<FacilityResult> search(User u, int categoryId, double kg, Double radiusKm) throws SQLException {
    String sql = "SELECT f.* FROM facilities f " +
                 "JOIN facilitycategories fc ON f.facilityid = fc.facilityid " +
                 "WHERE fc.categoryid = ? AND f.active = TRUE AND f.capacitykg >= ?";
    List<FacilityResult> results = new ArrayList<>();
    try (Connection c = Db.get(); PreparedStatement ps = c.prepareStatement(sql)) {
        ps.setInt(1, categoryId);
        ps.setDouble(2, kg);
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                double d = distanceKm(u.getLat(), u.getLon(),
                                      rs.getDouble("latitude"), rs.getDouble("longitude"));
                if (radiusKm == null || d <= radiusKm) {
                    results.add(new FacilityResult(rs.getInt("facilityid"), rs.getString("name"), d));
                }
            }
        }
    }
```
3) Database Connection and a Safe Query:
```java
public class Db {
    private static final String URL  = "jdbc:mysql://localhost:3306/ecycle";
    private static final String USER = System.getenv("ECYCLE_DB_USER");
    private static final String PASS = System.getenv("ECYCLE_DB_PASS"); // never hard-code credentials
    public static Connection get() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASS);
    }
}
```
4) Password hashing: passwords are stored as salted hashes, never plain text. This uses the jBCrypt library; a plain SHA-256 hash is not enough on its own
```java
String hash = BCrypt.hashpw(plainPassword, BCrypt.gensalt(12)); // on sign-up
boolean ok  = BCrypt.checkpw(enteredPassword, storedHash);       // on login
```
5) Submitting a request: it checks closures and capacity, stores the request, then emails without freezing the screen
```java
public int submit(User u, int facilityId, int categoryId, double kg,
                  String mode, LocalDate date, String notes) throws SQLException {
    if (date.isBefore(LocalDate.now())) throw new IllegalArgumentException("Date cannot be in the past");
    if (isClosed(facilityId, date))      throw new IllegalArgumentException("Facility is closed on this date");
    Facility f = facilityDao.find(facilityId);
    if (!f.isActive() || f.getCapacityKg() < kg) throw new IllegalArgumentException("Facility cannot accept this request");

    double d = distanceKm(u.getLat(), u.getLon(), f.getLat(), f.getLon());
    String sql = "INSERT INTO requests (createdat,userid,facilityid,categoryid,quantitykg,mode," +
                 "preferreddate,distancekm,notes,status) VALUES (?,?,?,?,?,?,?,?,?,'Pending')";
    int id;
    try (Connection c = Db.get();
         PreparedStatement ps = c.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
        ps.setLong(1, System.currentTimeMillis() / 1000);
        ps.setInt(2, u.getId());  ps.setInt(3, facilityId);  ps.setInt(4, categoryId);
        ps.setDouble(5, kg);      ps.setString(6, mode);     ps.setDate(7, Date.valueOf(date));
        ps.setDouble(8, d);       ps.setString(9, notes);
        ps.executeUpdate();
        try (ResultSet keys = ps.getGeneratedKeys()) { keys.next(); id = keys.getInt(1); }
    }
    Mailer.sendAsync(u.getEmail(), "Request #" + id + " received", "We received your request.");
    Mailer.sendAsync(Config.ADMIN_EMAIL, "New request #" + id, u.getCompanyName() + " submitted " + kg + " kg.");
    return id;
}
```
6) Non-blocking email: this keeps the Swing window responsive and helps meet the 5-second email requirement
```java
public class Mailer {
    private static final ExecutorService POOL = Executors.newFixedThreadPool(2);

    public static void sendAsync(String to, String subject, String body) {
        POOL.submit(() -> {
            try {
                MimeMessage m = new MimeMessage(session());
                m.setFrom(new InternetAddress(Config.FROM));
                m.setRecipients(Message.RecipientType.TO, to);
                m.setSubject(subject);
                m.setText(body);
                Transport.send(m);
            } catch (MessagingException e) {
                e.printStackTrace(); // log, and do not crash the UI
            }
        });
    }
}
```
7) Status update: only valid transitions are allowed, and capacity drops when a job is completed
```java
public void updateStatus(int requestId, String newStatus, String reason) throws SQLException {
    Request r = requestDao.find(requestId);
    if (r.isClosed()) throw new IllegalStateException("This request is already closed");
    if ("Rejected".equals(newStatus) && (reason == null || reason.isBlank()))
        throw new IllegalArgumentException("A reason is required");

    try (Connection c = Db.get()) {
        c.setAutoCommit(false); // status change and capacity change succeed or fail together
        try (PreparedStatement a = c.prepareStatement(
                 "UPDATE requests SET status=?, rejectreason=? WHERE requestid=?")) {
            a.setString(1, newStatus); a.setString(2, reason); a.setInt(3, requestId);
            a.executeUpdate();
        }
        if ("Completed".equals(newStatus)) {
            try (PreparedStatement b = c.prepareStatement(
                     "UPDATE facilities SET capacitykg = capacitykg - ? WHERE facilityid=?")) {
                b.setDouble(1, r.getQuantityKg()); b.setInt(2, r.getFacilityId());
                b.executeUpdate();
            }
        }
        c.commit();
    }
    Mailer.sendAsync(r.getUserEmail(), "Request #" + requestId + " " + newStatus,
                     reason == null ? "Status updated." : reason);
}
```
    results.sort(Comparator.comparingDouble(FacilityResult::getDistanceKm));
    return results;
}
