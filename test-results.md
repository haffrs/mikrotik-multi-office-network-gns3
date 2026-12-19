# Test Results

Fill in the result column with a screenshot link or a short note for every test that you ran.

| # | Test | Method | Result |
|---|---|---|---|
| 1 | OSPF connectivity | Ping R-Cabang1 to R-Pusat, and R-Cabang2 to R-Pusat | |
| 2 | Internet access | Browse to google.co.id from PC-Cabang1 and PC-Cabang2 | |
| 3 | Port forwarding (dst-nat) | From PC-Public, open the web server through `http://kantorpusat.co.id` and through its IP address | |
| 4 | VPN | From PC-Cabang1 and PC-Cabang2, open the web server by its internal IP address | |
| 5 | Firewall filter on R-Pusat | Ping R-Pusat from PC-Cabang1 (allowed) and from PC-Public (blocked) | |
| 6 | Cloudflare Tunnel | Open the server domain from a phone and from the host laptop | |
