試験名を入れます。定数(Constant)はCoding Styleに従い"k"を先頭に付けてCamelCaseで表記し、ファイルの先頭に記載

    kStudyId <- "JALSG-AML201"

setwdで作業フォルダを移動し、フォルダ内のファイル名一覧をfilenamesに入れます

    setwd(kStudyId)
    setwd("./input/rawdata")
    filenames <- list.files()

空文字""をNAに変換しながら、CP932=Shift-JISで読み込みます

    rawdata <- read.csv(filenames[1], as.is = T, na.strings = c(""), fileEncoding = "CP932")

作業フォルダはプロジェクトディレクトリーに戻しておきます

    setwd("../..")

空行があったので削除します。is.na()はその値がNAかどうかを真偽で返します

    dataset <- rawdata[!is.na(rawdata$検体ID), ]

レコード行数分のdata frameを作成します。

    dm <- data.frame(STUDYID = rep(kStudyId, nrow(dataset)))

[WIP]
文字列結合はpasteで行います。

    dm$USUBJID <- paste(kStudyId, dataset$検体ID, sep = "-")

3つ以上の分岐はif文をforで行数分(nrow)ループします。

    for (i in 1:nrow(dataset)) {
        if (is.na(dataset$寛解導入療法[i])) {
        dm$ARMCD[i] <- "SCRNFAIL"
        } else if (is.na(dataset$地固め療法群[i])) {
        dm$ARMCD[i] <- "INDFAIL"
        } else {
        dm$ARMCD[i] <- paste(substr(dataset$寛解導入療法[i], 1, 1), substr(dataset$地固め療法群[i], 1, 1), sep = "-")
        }
    }

保存する際に行番号は付与せず(row.names = F),NAは空文字""に変換します。

    setwd("./output/SDTM")
    write.csv(dm, "DM.csv", row.names = F, na = "")
