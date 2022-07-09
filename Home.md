Welcome to the monster-finances wiki!


### Repositories

https://github.com/monster-apps/monster-finances

https://github.com/monster-apps/pre-commit-hooks


### App flow

[![](https://mermaid.ink/img/pako:eNptkT9vwyAQxb_K6eZE2T008r9OVZZ0MxmumCYoMURwbhXZ_u4Fm6apFBbQu997d8CA0rYKMzw6up7gvRIGwsqbN-0ZSErbG_aH9fplnBXNqhuhSBRE_fViibU5wkfPbM0IKaNo8sUO7Mh4kqyt8YfnnjJ54F-nTd1qvhfLZqe-Z-kxcZ6tIHm-Z6XpyliY6VSoHvQ9fanNM1f11yTdfpn4ka0XtB4iFm6xnSIC4035kAOpOtt2doR8EYSJO66wU64j3YZHH6IikE-qUwKzcGzJnQUKMwWuv7bEKvawDrNPuni1QurZ7m9GYsauV79QpSl8YJeo6Qf4uZl1)](https://mermaid-js.github.io/mermaid-live-editor/edit#pako:eNptkT9vwyAQxb_K6eZE2T008r9OVZZ0MxmumCYoMURwbhXZ_u4Fm6apFBbQu997d8CA0rYKMzw6up7gvRIGwsqbN-0ZSErbG_aH9fplnBXNqhuhSBRE_fViibU5wkfPbM0IKaNo8sUO7Mh4kqyt8YfnnjJ54F-nTd1qvhfLZqe-Z-kxcZ6tIHm-Z6XpyliY6VSoHvQ9fanNM1f11yTdfpn4ka0XtB4iFm6xnSIC4035kAOpOtt2doR8EYSJO66wU64j3YZHH6IikE-qUwKzcGzJnQUKMwWuv7bEKvawDrNPuni1QurZ7m9GYsauV79QpSl8YJeo6Qf4uZl1)

<sub>✏️ [Edit chart](https://github.com/monster-apps/monster-finances/wiki/Documentation#diagrams-charts)</sub>




### Folders structure
    .
    ├── ...
    ├── lib/
    |   ├── data/
    |   |   ├── database/
    |   |   |   ├── entities/   # objectbox relational schema
    |   |   |   ├── queries/    # object box queries
    |   |   |   ├── store/      # initialization of objectbox that will be stored in riverpod
    │   ├── providers/          # state management via riverpod
    │   ├── utils/              # shared helpers
    │   ├── views/              # app pages widgets
    │   ├── widgets/            # shared components between multiple pages
    └── ....
