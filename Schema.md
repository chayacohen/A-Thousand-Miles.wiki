Users: 

username / string, required 
email  / string, required
password / string, required
address / string, required
itineraries / array of itinerary object ids 
timestamps

Itinerary: 
user_id / integer, required
title / string, required
description / text 
attractions / array of attraction object ids 
start_address / string, required
start_lat / float, required
start_lng / float, required
end_address / string, required
end_lat / float, required
end_lng / float, required
start_date 
end_date 

Attractions: 
lat / float, required
lng / float, required
title / string, required
itineraries / array of itinerary object ids, required

Lines: 
lat_lng_pairs / [{lat: ? lng: ?}]
TBD 