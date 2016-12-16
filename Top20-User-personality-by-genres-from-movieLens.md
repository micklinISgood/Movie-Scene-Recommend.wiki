### Select the union of genres, where rating >= 4 for each user
```sql
table ratings(
  uid int,
  mid int,
  rating float4,
  genres text
)
```

```sql
create table personality as select union(genres) as p,uid from (select genres,uid from ratings where rating >=4 group by uid, genres) as ha group by uid
```

[src](https://github.com/micklinISgood/Movie-Scene-Recommend/blob/master/movie_data/personality.py#L9-L32)

### Group the Top20 common personality
```sql
select p as personality, sum(id) as population from personality group by p order by sum(id) desc limit 20
```

[src](https://github.com/micklinISgood/Movie-Scene-Recommend/blob/master/movie_data/top20personality.py)

### Result
```sql
personality: Action|Adventure|Animation|Children|Comedy|Crime|Documentary|Drama|Fantasy|Film-Noir|Horror|IMAX|Musical|Mystery|Romance|Sci-Fi|Thriller|War|Western 
population: 12786

personality: Action|Adventure|Animation|Children|Comedy|Crime|Drama|Fantasy|Horror|IMAX|Musical|Mystery|Romance|Sci-Fi|Thriller|War|Western 
population: 8455

personality: Action|Adventure|Animation|Children|Comedy|Crime|Drama|Fantasy|Film-Noir|Horror|IMAX|Musical|Mystery|Romance|Sci-Fi|Thriller|War|Western 
population: 5486

personality: Action|Adventure|Animation|Children|Comedy|Crime|Drama|Fantasy|Horror|IMAX|Musical|Mystery|Romance|Sci-Fi|Thriller|War 
population: 3886

personality: Action|Adventure|Animation|Children|Comedy|Crime|Documentary|Drama|Fantasy|Horror|IMAX|Musical|Mystery|Romance|Sci-Fi|Thriller|War|Western 
population: 3804

personality: Action|Adventure|Animation|Children|Comedy|Crime|Documentary|Drama|Fantasy|Film-Noir|Horror|Musical|Mystery|Romance|Sci-Fi|Thriller|War|Western 
population: 3425

personality: Action|Adventure|Animation|Children|Comedy|Crime|Drama|Fantasy|Film-Noir|Horror|Musical|Mystery|Romance|Sci-Fi|Thriller|War|Western 
population: 2337

personality: Action|Adventure|Animation|Children|Comedy|Crime|Drama|Fantasy|Horror|Musical|Mystery|Romance|Sci-Fi|Thriller|War|Western 
population: 2160

personality: Action|Adventure|Animation|Children|Comedy|Crime|Drama|Fantasy|Horror|Musical|Mystery|Romance|Sci-Fi|Thriller|War 
population: 1785

personality: Action|Adventure|Animation|Children|Comedy|Crime|Documentary|Drama|Fantasy|Film-Noir|Horror|IMAX|Musical|Mystery|Romance|Sci-Fi|Thriller|War 
population: 1751

personality: Action|Adventure|Animation|Children|Comedy|Crime|Drama|Fantasy|Film-Noir|Horror|IMAX|Musical|Mystery|Romance|Sci-Fi|Thriller|War 
population: 1643

personality: Action|Adventure|Animation|Children|Comedy|Crime|Documentary|Drama|Fantasy|Horror|IMAX|Musical|Mystery|Romance|Sci-Fi|Thriller|War 
population: 1620

personality: Action|Adventure|Animation|Children|Comedy|Crime|Drama|Fantasy|IMAX|Musical|Mystery|Romance|Sci-Fi|Thriller|War|Western 
population: 1553

personality: Action|Adventure|Animation|Children|Comedy|Crime|Drama|Fantasy|IMAX|Musical|Mystery|Romance|Sci-Fi|Thriller|War 
population: 1222

personality: Action|Adventure|Animation|Children|Comedy|Crime|Drama|Fantasy|Horror|IMAX|Musical|Romance|Sci-Fi|Thriller|War|Western 
population: 1040

personality: Action|Adventure|Animation|Children|Comedy|Crime|Drama|Fantasy|Horror|IMAX|Mystery|Romance|Sci-Fi|Thriller|War 
population: 963

personality: Action|Adventure|Animation|Children|Comedy|Crime|Drama|Fantasy|Film-Noir|Horror|Musical|Mystery|Romance|Sci-Fi|Thriller|War 
population: 923

personality: Action|Adventure|Animation|Children|Comedy|Crime|Drama|Fantasy|Horror|Mystery|Romance|Sci-Fi|Thriller|War 
population: 896

personality: Action|Adventure|Animation|Children|Comedy|Crime|Documentary|Drama|Fantasy|Horror|Musical|Mystery|Romance|Sci-Fi|Thriller|War|Western 
population: 849

personality: Action|Adventure|Animation|Children|Comedy|Crime|Drama|Fantasy|Horror|IMAX|Mystery|Romance|Sci-Fi|Thriller|War|Western 
population: 849
```