# Bumper-IF firmware

## 概要

バンパセンサインタフェース基板ファームウェアです。SCIP2.0にほぼ互換性があります。(時刻合わせコマンドなども含めて実装済み。)

![取得データ表示例](wiki/images/bumper-if-ros.gif)


## 取得できるデータ

データの形式は、SCIP2.0の仕様に準じます。接触が検出されていない方向は0(無限遠エラー)、接触が検出されると設定された距離値を返します。

![取得データの例](wiki/images/bumper-if-data-range.png)

## 目次
* [[パラメータ設定|Parameter_Settings]]
* [[チュートリアル|Tutorial]]
