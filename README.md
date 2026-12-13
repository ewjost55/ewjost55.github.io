# household-inbox

A one-page, phone-friendly inbox for a household to-do server. This repo holds **code only**: no data and no keys.

The page reads a personal view-only key from the link fragment (`#k=…`), which browsers never send to the host. It then loads that person's items from a private backend. Without a key it shows nothing.
