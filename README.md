# Shelfie Verification Analytics Dashboard

A standalone web dashboard for monitoring verification request analytics in real-time.

## 🌐 **Live Dashboard URL**

**Production URL**: https://giggle-token.github.io/shelfie-verification-analytics/

## 📊 **Features**

- **Real-time Analytics**: Live verification request monitoring
- **Time Range Filters**: 7 days, 30 days, 90 days, all time
- **Overview Metrics**: Total requests, approval rate, review time, pending count
- **Visual Charts**: Trends, rejection reasons, category performance
- **Admin Performance**: Track reviewer efficiency and approval rates
- **Auto-refresh**: Updates every 30 seconds
- **Mobile Responsive**: Works on all devices

## 🚀 **Deployment**

### **Option 1: GitHub Pages (Recommended)**

1. **Create GitHub Repository**:
   ```bash
   # Create new repository: shelfie-verification-analytics
   git init
   git add .
   git commit -m "Initial verification analytics dashboard"
   git branch -M main
   git remote add origin https://github.com/GIGGLE-TOKEN/shelfie-verification-analytics.git
   git push -u origin main
   ```

2. **Enable GitHub Pages**:
   - Go to repository Settings
   - Scroll to "Pages" section
   - Source: Deploy from branch (main)
   - Save

3. **Access Dashboard**:
   - URL: `https://giggle-token.github.io/shelfie-verification-analytics/`

### **Option 2: Cloudflare Pages**

1. **Upload Files**: Drag and drop `index.html` to Cloudflare Pages
2. **Custom Domain**: Add your domain (optional)
3. **Access**: Your custom URL

### **Option 3: Netlify**

1. **Drag & Drop**: Upload `index.html` to Netlify
2. **Instant Deploy**: Get live URL immediately
3. **Custom Domain**: Add your domain (optional)

## 🔧 **Configuration**

### **API Endpoint**
Update the API URL in `index.html`:
```javascript
const API_URL = 'https://api.shelfieplatform.com/api';
```

### **Authentication**
For production, add proper authentication:
```javascript
headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_ADMIN_TOKEN'
}
```

## 📱 **Usage**

1. **Open Dashboard**: Navigate to the live URL
2. **Select Time Range**: Choose 7d, 30d, 90d, or all time
3. **View Metrics**: See overview cards and detailed analytics
4. **Auto-refresh**: Dashboard updates every 30 seconds
5. **Mobile Access**: Works on phones, tablets, and desktops

## 🎯 **Metrics Tracked**

### **Overview**
- Total verification requests
- Approval rate percentage
- Average review time
- Pending requests count

### **Trends**
- Daily request submissions
- Daily approvals
- Daily rejections
- Time-series data

### **Rejection Analysis**
- Top rejection reasons
- Percentage breakdown
- Request counts

### **Category Performance**
- Approval rates by category (actor, musician, athlete, etc.)
- Request counts per category
- Performance trends

### **Badge Distribution**
- Person (Blue) badges
- Organization (Green) badges
- Brand (Gold) badges
- Government (Purple) badges

### **Admin Performance**
- Reviews per admin
- Average review time
- Approval rates
- Efficiency metrics

## 🔄 **Auto-refresh**

- **Interval**: Every 30 seconds
- **Manual Refresh**: Click refresh button
- **Status Indicator**: Green dot = connected, Red dot = error
- **Last Update**: Shows timestamp of last data fetch

## 📊 **Sample Data**

The dashboard displays real-time data from your Shelfie API:

```json
{
  "overview": {
    "totalRequests": 47,
    "approvalRate": 74.5,
    "avgReviewTime": 2.3,
    "pendingRequests": 12
  },
  "trends": [...],
  "rejectionReasons": [...],
  "byCategory": [...],
  "byBadgeType": [...],
  "adminPerformance": [...]
}
```

## 🛠️ **Customization**

### **Colors**
Update CSS variables for brand colors:
```css
:root {
  --primary-color: #1DA1F2;
  --success-color: #10B981;
  --warning-color: #F59E0B;
  --error-color: #EF4444;
}
```

### **Refresh Interval**
Change auto-refresh timing:
```javascript
// Every 30 seconds (current)
setInterval(loadAnalytics, 30000);

// Every 60 seconds
setInterval(loadAnalytics, 60000);
```

### **API Endpoints**
Add more data sources:
```javascript
// Add more API calls
const trendsData = await fetch(`${API_URL}/verification/trends`);
const adminData = await fetch(`${API_URL}/verification/admins`);
```

## 🔐 **Security**

### **Public Access**
- Dashboard is publicly accessible
- No sensitive data exposed
- Only aggregated metrics shown

### **API Protection**
- Backend API should have proper authentication
- Rate limiting recommended
- CORS configuration needed

## 📈 **Analytics Benefits**

### **For Admins**
- Track verification performance
- Identify bottlenecks
- Monitor reviewer efficiency
- Optimize approval processes

### **For Management**
- High-level metrics overview
- Trend analysis
- Performance benchmarking
- Data-driven decisions

### **For Operations**
- Real-time monitoring
- Alert on issues
- Capacity planning
- Quality assurance

## 🚀 **Next Steps**

1. **Deploy Dashboard**: Follow deployment steps above
2. **Configure API**: Update API endpoint and authentication
3. **Test Access**: Verify dashboard loads correctly
4. **Share URL**: Provide link to admin team
5. **Monitor Usage**: Track dashboard access and usage

## 📞 **Support**

- **Dashboard Issues**: Check browser console for errors
- **API Issues**: Verify backend API is running
- **Deployment**: Follow GitHub Pages setup guide
- **Customization**: Modify HTML/CSS as needed

---

**🎉 Your verification analytics dashboard is ready for 24/7 monitoring!**
