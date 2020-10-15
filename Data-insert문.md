---tbl_head---

INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('칠성사이다',30,500,1500,0,0,10011111,1001);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('콘트녹차',50,500,2000,0,0,10011112,1001);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('샤인토마토',7,2000,5500,50,0,10021113,1002);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('돼지고기',7,3000,5000,0,0,10031114,1003);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('소고기',7,5000,10000,0,0,10031115,1003);

INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('승용닭가슴살',7,1000,1800,0,0,10031116,1003);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('은혜비비빅',14,300,700,0,0,20011111,2001);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('빠삐코',14,300,500,0,0,20011112,2001);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('냉동만두',14,1000,3500,0,0,20021113,2002);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('냉동피자',30,2500,5000,10,0,20021114,2002);

INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('조청',50,500,1500,0,0,30011115,3001);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('육개장',20,500,800,0,0,30021116,3002);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('지인솔트',50,1000,3500,0,10,30031117,3003);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('발가락양말',999,500,1500,0,0,40011111,4001);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('면봉',999,100,500,0,0,40021112,4002);

INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('세면도구',999,2000,3500,0,0,40031113,4003);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('남현맥주',30,1000,2500,0,0,50011111,5001);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('유진진로',999,500,1900,0,0,50011112,5001);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('레종썬프레쏘',999,500,4500,0,0,50021113,5002);
INSERT INTO tbl_head(pname,expire_term,get_price,sell_price,discount_rate,status,barcode,category) 
values('보햄시가no1',999,500,4500,0,0,50021114,5002);


---tbl_scrap---

ALTER SESSION SET nls_date_format='YYYY-MM-DD';

insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10011234, '콜라', 1001, 500, '2020-07-25', '2020-07-25', 10);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10012234, '바나나우유', 1001, 500, '2020-07-25', '2020-07-25', 5);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10012239, '딸기우유', 1001, 500, '2020-07-22', '2020-07-22', 5);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 30011111, '바나나킥', 3001, 1000, '2020-07-25', '2020-07-25', 8);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 20011554, '소프트콘', 2001, 500, '2020-07-22', '2020-07-22', 10);

insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10021282, '세척사과', 1002, 2000, '2020-07-20', '2020-07-20', 2);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10021983, '파인애플', 1002, 1500, '2020-07-20', '2020-07-20', 6);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10031827, '소불고기', 1003, 2900, '2020-07-21', '2020-07-21', 2);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 30021332, '너구리라면', 3002, 700, '2020-07-21', '2020-07-21', 5);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 20021117, '냉동피자', 2002, 2000, '2020-07-22', '2020-07-22', 3);

insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 20021117, '냉동피자', 2002, 2000, '2020-06-22', '2020-06-22', 2);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10012234, '바나나우유', 1001, 500, '2020-06-25', '2020-06-25', 3);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10012239, '딸기우유', 1001, 500, '2020-06-22', '2020-06-22', 2);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 20011554, '소프트콘', 2001, 500, '2020-06-22', '2020-06-22', 10);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10011234, '콜라', 1001, 500, '2020-06-25', '2020-06-25', 6);

insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10011234, '콜라', 1001, 500, '2020-07-29', '2020-07-29', 10);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10012234, '바나나우유', 1001, 500, '2020-07-05', '2020-07-05', 5);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10012239, '딸기우유', 1001, 500, '2020-07-02', '2020-07-02', 5);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 30011234, '새우깡', 3001, 1000, '2020-07-15', '2020-07-15', 8);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 30021234, '신라면', 3002, 1000, '2020-07-02', '2020-07-02', 10);

insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10021282, '세척사과', 1002, 2000, '2020-07-02', '2020-07-02', 2);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10021983, '파인애플', 1002, 1500, '2020-07-02', '2020-07-02', 6);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10031827, '소불고기', 1003, 2900, '2020-07-01', '2020-07-01', 2);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 30021332, '너구리라면', 3002, 700, '2020-07-01', '2020-07-01', 5);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 20021117, '냉동피자', 2002, 2000, '2020-07-09', '2020-07-09', 3);

insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 20011113, '더위사냥', 2001, 550, '2020-06-12', '2020-06-12', 2);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 20011114, '월드콘', 2001, 700, '2020-06-15', '2020-06-15', 3);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10012239, '딸기우유', 1001, 500, '2020-06-12', '2020-06-12', 2);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 20011554, '소프트콘', 2001, 500, '2020-06-12', '2020-06-12', 10);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10011234, '콜라', 1001, 500, '2020-06-15', '2020-06-15', 6);

insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 30021912, '불닭볶음면', 3002, 950, '2020-07-29', '2020-07-29', 5);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 10031617, '샌드위치', 2001, 2000, '2020-07-25', '2020-07-25', 3);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 30011197, '단팥빵', 3001, 700, '2020-07-29', '2020-07-29', 1);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 30011917, '피자빵', 3001, 700, '2020-07-29', '2020-07-29', 2);
insert into tbl_scrap values(seq_scrap_no.nextval, 'member', 30012827, '치즈케잌', 3001, 2700, '2020-07-30', '2020-07-30', 2);
