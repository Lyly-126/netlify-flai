# render.yaml - Cấu hình cho Render Static Site

# Cách deploy trên Render:
# 1. Push code lên GitHub
# 2. Vào Render.com -> New -> Static Site
# 3. Connect GitHub repo
# 4. Build Command: (để trống)
# 5. Publish Directory: .
# 6. Add rewrite rules trong Dashboard

# QUAN TRỌNG: Sau khi deploy, vào Settings -> Redirects/Rewrites và thêm:
# 
# Source: /join/*
# Destination: /join/index.html
# Action: Rewrite
#
# Source: /category/*  
# Destination: /category/index.html
# Action: Rewrite
