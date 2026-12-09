#파일 내용
img1.jpg,금붕어,"goldfish, Carassius auratus",86.61% (0.8661),"rock beauty (0.21%), eft (0.20%), diaper (0.19%), axolotl (0.19%)"
<img width="678" height="452" alt="img1" src="https://github.com/user-attachments/assets/3c72f6fc-58bd-49c4-9433-db7a6f281075" />

img2.jpg,흑조,"black swan, Cygnus atratus",89.76% (0.8976),"ostrich (0.25%), goose (0.19%), flamingo (0.09%), caldron (0.09%)"
<img width="250" height="300" alt="img2" src="https://github.com/user-attachments/assets/0fd52737-fa6a-4b55-b420-f51bf83e88f7" />

img3.jpg,골든 리트리버,golden retriever,87.23% (0.8723),"Labrador retriever (4.09%), Tibetan mastiff (0.70%), kuvasz (0.39%), Saint Bernard (0.34%)"
<img width="548" height="364" alt="img3" src="https://github.com/user-attachments/assets/e588e7a4-9a2e-46f7-84f9-91abcb993dfc" />

img4.jpg,호랑이,"tiger, Panthera tigris",79.58% (0.7958),"tiger cat (7.34%), jaguar (0.76%), lynx (0.54%), zebra (0.12%)"
<img width="447" height="447" alt="img4" src="https://github.com/user-attachments/assets/b3dc09eb-fcae-4c32-8dd8-a7d5ee3370e4" />

img5.jpg,자이언트 판다,"giant panda, panda, panda bear, coon bear, Ailuropoda melanoleuca",(Top-1 일치),"Eskimo dog, husky, indri, soccer ball, lesser panda, red panda"
<img width="679" height="452" alt="img5" src="https://github.com/user-attachments/assets/1e3e23db-64d7-43be-bd54-13a411ac83e7" />


#상세 출력 코드
--result
{
    "img1.jpg":{
        "label":[
            "goldfish, Carassius auratus",
            "rock beauty, Holocanthus tricolor",
            "eft",
            "diaper, nappy, napkin",
            "axolotl, mud puppy, Ambystoma mexicanum"
        ],
        "prob":[
            0.8660564423,
            0.0020759066,
            0.0020453448,
            0.0019168425,
            0.0018756273
        ]
    },
    "img2.jpg":{
        "label":[
            "black swan, Cygnus atratus",
            "ostrich, Struthio camelus",
            "goose",
            "flamingo",
            "caldron, cauldron"
        ],
        "prob":[
            0.8975908756,
            0.0024953785,
            0.001855933,
            0.0009429466,
            0.0008820024
        ]
    },
    "img3.jpg":{
        "label":[
            "golden retriever",
            "Labrador retriever",
            "Tibetan mastiff",
            "kuvasz",
            "Saint Bernard, St Bernard"
        ],
        "prob":[
            0.872254014,
            0.0408600494,
            0.0070378832,
            0.003876758,
            0.003449162
        ]
    },
    "img4.jpg":{
        "label":[
            "tiger, Panthera tigris",
            "tiger cat",
            "jaguar, panther, Panthera onca, Felis onca",
            "lynx, catamount",
            "zebra"
        ],
        "prob":[
            0.7957599759,
            0.0734070316,
            0.007599703,
            0.0054096733,
            0.0011913938
        ]
    },
    "img5.jpg":{
        "label":[
            "giant panda, panda, panda bear, coon bear, Ailuropoda melanoleuca",
            "Eskimo dog, husky",
            "indri, indris, Indri indri, Indri brevicaudatus",
            "soccer ball",
            "lesser panda, red panda, panda, bear cat, cat bear, Ailurus fulgens"
        ],
        "prob":[
            0.9296147227,
            0.0015786818,
            0.0014219781,
            0.001276564,
            0.0011591422
        ]
    }
}
