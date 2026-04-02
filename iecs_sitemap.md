# 逢甲大學資訊工程學系 (FCU IECS) 網站地圖

以下為網站的主要架構與子選單：

```mermaid
graph LR
    Root[逢甲大學資訊工程學系] --> Nav1(招生 / Admission)
    Root --> Nav2(關於本系)
    Root --> Nav3(課程介紹)
    Root --> Nav4(系所成員)
    Root --> Nav5(訊息與公告)
    Root --> Nav6(問卷回饋)
    Root --> Nav7(語系切換 / English)
    Root --> Footer1(快速連結)
    Root --> Footer2(常用服務)

    %% 招生 / Admission
    Nav1 --> N1_1(新生專區)
    Nav1 --> N1_2(學士班)
    Nav1 --> N1_3(碩士班)
    Nav1 --> N1_4(博士班)
    Nav1 --> N1_5(Admission)

    %% 關於本系
    Nav2 --> N2_1(本系介紹)
    Nav2 --> N2_2(教學資源)
    Nav2 --> N2_3(大事紀要)
    Nav2 --> N2_4(系友專區)

    %% 系所成員
    Nav4 --> N4_1(系主任)
    Nav4 --> N4_2(榮譽特聘講座)
    Nav4 --> N4_3(講座教授)
    Nav4 --> N4_4(特約講座)
    Nav4 --> N4_5(特聘教授)
    Nav4 --> N4_6(專任教師)
    Nav4 --> N4_7(兼任教師)
    Nav4 --> N4_8(行政人員)
    Nav4 --> N4_9(退休教師)

    %% 訊息與公告
    Nav5 --> N5_1(系所亮點)
    Nav5 --> N5_2(學生專欄)
    Nav5 --> N5_3(國際交流)
    Nav5 --> N5_4(課務公告)
    Nav5 --> N5_5(事務公告)
    Nav5 --> N5_6(演講公告)
    Nav5 --> N5_7(一般活動公告)
    Nav5 --> N5_8(競爭力活動公告)
    Nav5 --> N5_9(企業徵才)
    Nav5 --> N5_10(系友活動)

    %% 問卷回饋
    Nav6 --> N6_1(畢業生問卷)
    Nav6 --> N6_2(系友問卷)
    Nav6 --> N6_3(雇主問卷)
    Nav6 --> N6_4(研究所考取問卷)

    %% 快速連結 (Footer)
    Footer1 --> F1_1(逢甲大學)
    Footer1 --> F1_2(ilearn2.0)
    Footer1 --> F1_3(資訊電機學院)

    %% 常用服務 (Footer)
    Footer2 --> F2_1(課程檢索系統)
    Footer2 --> F2_2(研討室借用系統)
    Footer2 --> F2_3(資電學院資源借用)
    Footer2 --> F2_4(專題計畫管理系統)
    Footer2 --> F2_5(產學實習管理系統)