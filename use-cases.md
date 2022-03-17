# How to count the adverse reaction report regarding the COVID19 vaccine?

## Setting
- Build Jader-mysql-docke according to [readme](https://github.com/haRimi-epi/Jader-mysql-docker#readme)
  - Here, I used pmdacasereport202202.zip as Jader datasets.
- Access your Jader-mysql-docke
  - MySQL username: root
  - MySQL userpass: root
  - If your are using Mac OS, [Sequel Ace](https://sequel-ace.com) is a good GUI tool.

## Example SQL for counting the adverse reaction report regarding the COVID19 vaccine.
- The result might be including therapeutic medicines for treating COVID19. 
- You NEED to consider the most appropriate retrieval keyword(s) for searching reports instead of "%コロナ%" or "%COVID%"

~~~sql
SELECT distinct
  c.gen_name
  ,c.bland_name
  ,c.reac
  ,count(*) as num
FROM (
  SELECT distinct
    a.*
    ,b.reac
  FROM (
    SELECT distinct
      id
      ,gen_name
      ,bland_name
    FROM drug 
    WHERE gen_name like "%コロナ%" or gen_name like "%COVID%"
  ) a
  LEFT OUTER JOIN reac b
  ON a.id = b.id
) c
group by
  c.gen_name
  ,c.bland_name
  ,c.reac
order by desc num
;
~~~

### result

![image](https://user-images.githubusercontent.com/101379629/158725695-247511de-e7a8-4318-afaa-b9102b9b4d0a.png)
