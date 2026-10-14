Data Flow Progress:
1. Raw Layer: The tables in their raw form. This is the table how it is in the database.
2. Staging Layer: This is where we use a CTE (Common Table Expresison) to be able to create a view example is below -

-- Naming the CTE
WITH raw_listings AS (
-- Selecting what we need form the original raw table
    SELECT * FROM AIRBNB.RAW.RAW_LISTINGS
)

-- selecting and renaming columns 

SELECT 
    ID AS listing_id,
    name as listing_name,
    listing_url,
    room_type,
    minimum_nights,
    host_id,
    price as price_str,
    created_at,
    updated_at
from 
-- selecting from raw_listings CTE
    raw_listings


