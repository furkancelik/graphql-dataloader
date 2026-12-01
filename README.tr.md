# graphql-dataloader

[English](README.md) · **Türkçe**

Her veritabanı isteğini sayarak N+1'li bir resolver ile DataLoader'lı toplu sorguyu karşılaştıran Apollo Server + MongoDB denemesi (2020).

> **Durum:** Arşivlendi. 2020 tarihli deneme; kayıt için duruyor, artık geliştirilmiyor.

Mart 2020'de N+1 sorununu kendi gözümle görmek için yazdım. [graphql-boilerplate](https://github.com/furkancelik/graphql-boilerplate)'in resolver düzenini CommonJS'e çevirerek kullanıyor; ama MongoDB'ye Mongoose yerine resmi sürücüyle bağlanıyor, böylece sürücünün debug logger'ı her cursor isteği için numaralı bir satır basabiliyor.

`Post.user` her gönderi için ayrı bir sorgu atıyor (N+1 durumu, kodda işaretli). `User.posts` ise istenen bütün kullanıcıların gönderilerini tek bir `$in` sorgusuyla getiren bir DataLoader'dan geçiyor. Batch fonksiyonu kullanıcı başına bir liste yerine hâlâ tek bir düz liste döndürüyor; yani deneme sorgu sayısındaki düşüşü gösteriyor ama bitmiş bir resolver değil. Desenin çalışan hâli üç gün sonra yazdığım [gql-api](https://github.com/furkancelik/gql-api)'de.

## Özellikler
- Şema: `users`, `user(id)`, `posts`, `post(id)` sorguları; `createUser`, `createPost` mutation'ları.
- Her GraphQL isteğinde kaç veritabanı çağrısı yapıldığını saymak için MongoDB istek günlüğü (`MONGO DB REQUEST n: …`).
- Toplamasız `Post.user` ile DataLoader'lı `User.posts` yan yana.

## Kullanılan teknolojiler
- Node.js (CommonJS), Express 4, apollo-server-express 2.11, graphql 14, graphql-import
- MongoDB Node.js sürücüsü 3.x (Mongoose 5.9 üzerinden kuruluyor), dataloader 2.0, lodash

## Proje yapısı
```text
server.js              # MongoDB bağlantısı + istek günlüğü, DataLoader, Apollo Server
graphql/
  schema.graphql       # types/*.graphql dosyalarını içe aktarır
  types/               # user.graphql, post.graphql
  resolvers/
    queries/           # users, user, posts, post
    mutations/         # createUser, createPost
    user.js            # User.posts (DataLoader)
    post.js            # Post.user (gönderi başına bir sorgu)
```

## Yerelde çalıştırma
Yerel makinede MongoDB gerekiyor (bağlantı adresi `server.js`'e sabit yazılı); port `.env`'deki `PORT` değerinden geliyor.
```bash
yarn install
yarn start   # nodemon server.js
```
Sonra GraphQL Playground'u `http://localhost:5000/graphql` adresinde aç.

> 2020'de Apollo Server 2 ve MongoDB sürücüsü 3.x için yazıldı; güncel sürümlerde çalışması için büyük olasılıkla güncelleme gerekir.

## Mimari ailesi

2018-2020 arasında siteleri bir GraphQL API + React yönetim paneli mimarisi üzerine kurdum ve bu mimariyi sürekli geliştirdim. GitHub'a giren sürümler şunlar:

| Yıl | Repo | Rol | Öne çıkan teknoloji |
| --- | --- | --- | --- |
| 2018 | [cms](https://github.com/furkancelik/cms) | Yönetim paneli (CMS başlangıcı) | React 16, MobX 4, AdminLTE 2 |
| 2019 | [graphql-boilerplate](https://github.com/furkancelik/graphql-boilerplate) | API başlangıç şablonu | Apollo Server (Express), Mongoose, bcrypt, JWT |
| 2019 | [react-admin-v0.1](https://github.com/furkancelik/react-admin-v0.1) | Yönetim paneli | AdminLTE 3, Apollo Client hooks, JWT ile giriş |
| 2020 | [graphql-dataloader](https://github.com/furkancelik/graphql-dataloader) | Deneme | MongoDB sürücüsü, DataLoader, N+1 sorgu sayımı |
| 2020 | [gql-api](https://github.com/furkancelik/gql-api) | API | PostgreSQL, DataLoader, JWT, şema birleştirme |
| 2020 | [graphql-api-mongodb](https://github.com/furkancelik/graphql-api-mongodb) | API | Mongoose, DataLoader, JWT, dosya yükleme |
| 2020 | [react-admin](https://github.com/furkancelik/react-admin) | Yönetim paneli | Apollo Client, React Bootstrap, dosya yöneticisi |

`graphql-dataloader`, başlangıç şablonu ile sonraki API arasında duruyor: `graphql-boilerplate`'in iskeletinden çıkıyor ve `gql-api`'nin üç gün sonra doğru kurduğu toplu sorguyu deniyor.
