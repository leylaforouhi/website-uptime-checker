import http.client

def check_site(url):
    try:
        conn = http.client.HTTPSConnection(url, timeout=5)
        conn.request("GET", "/")
        response = conn.getresponse()
        print(f"Site: {url} | Status: {response.status} {response.reason}")
        conn.close()
    except Exception as e:
        print(f"Error checking {url}: {e}")

if __name__ == "__main__":
    check_site("www.google.com")
