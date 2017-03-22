`
# Constant
  # 試験名を入れます。定数はCoding Styleに従い"k"を先頭に付けてCamelCaseで表記し、ファイルの先頭に記載
kStudyId <- "JALSG-AML201"

# Load data
setwd(kStudyId)
setwd("./input/rawdata")  # setwdで作業フォルダを移動します
filenames <- list.files()  # フォルダ内のファイル名一覧をfilenamesに入れます
  # 空文字""をNAに変換しながら、CP932=Shift-JISで読み込みます
rawdata <- read.csv(filenames[1], as.is = T, na.strings = c(""), fileEncoding = "CP932")
setwd("../..")  # 作業フォルダはプロジェクトディレクトリーに戻しておきます

# Format data
dataset <- rawdata[!is.na(rawdata$検体ID), ]  # 空行があったので削除します。is.na()はその値がNAかどうかを真偽で返します
dm <- data.frame(STUDYID = rep(kStudyId, nrow(dataset)))  # レコード行数分のdata frameを作成します。
dm$DOMAIN <- "DM"
dm$USUBJID <- paste(kStudyId, dataset$検体ID, sep = "-")  # 文字列結合はpasteで行います。
dm$SUBJID <- dataset$検体ID
dm$RFSTDTC <- NA
# TODO(ohtsuka): 変数の順番に処理して加えていって下さい。GoogleSpreadsheetで下記作りました。
# dm$BRTHDTC <-
# dm$AGE <-
# dm$AGEU <-
# dm$SEX <-
for (i in 1:nrow(dataset)) {
  if (is.na(dataset$寛解導入療法[i])) {
    dm$ARMCD[i] <- "SCRNFAIL"
  } else if (is.na(dataset$地固め療法群[i])) {
    dm$ARMCD[i] <- "INDFAIL"
  } else {
    dm$ARMCD[i] <- paste(substr(dataset$寛解導入療法[i], 1, 1), substr(dataset$地固め療法群[i], 1, 1), sep = "-")
  }
}
# dm$ARM <-

# Save datasets
setwd("./output/SDTM")
write.csv(dm, "DM.csv", row.names = F, na = "")
# write.csv(ds, "DS.csv", row.names = F, na = "")
# write.csv(mh, "MH.csv", row.names = F, na = "")
# write.csv(rs, "RS.csv", row.names = F, na = "")
# write.csv(sc, "SC.csv", row.names = F, na = "")
setwd("../../..")`
