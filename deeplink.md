Đối với Adjust thì mình cũng có thể cross promote các app với nhau (vd app A và app B). Em sẽ set up như sau nha:
1. Vào app B, tạo tracking link với network là None/ App cross promotion (do mình k chạy quảng cáo qua adnetwork)
Mình sẽ có link dạng như sau: https://app.adjust.com/123abc

2. Mình có thể thêm các parameter vào tracker (optional)
+ lấy device ID của user để Adjust có thể làm deterministic attribution (phần này team dev sẽ cần có 1 đoạn code để tự lấy devive ID gắn vào parameter trên tracker em nhé)
idfa={device_id}
gps_adid={device_id}
=> tracker sẽ có dạng:  https://app.adjust.com/123abc?idfa={device_id}&gps_adid={device_id}

+ enrich thêm thông tin của campaign:
campaign={campaign_name}
adgroup={adgroup_name}
creative={creative_name}
=> giả sử chị muốn tạo campaign "summer", adgroup "june", creative là "banner" thì tracker sẽ là https://app.adjust.com/123abc?idfa={device_id}&gps_adid={device_id}&campaign=summer&adgroup=june&creative=banner

3. Dùng link trên để embed trên app A