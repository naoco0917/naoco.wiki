# naocoの概要
<p>
naocoはNew generation Aspect Oriented Compact Objectsの略です。<br/>
一般的なRDBMSやファイルを使用したアプリケーションの、MVCモデルのModel層フレームワークとして開発しました。<br/>
主に以下の機能を実装しています。
</p>
<table>
  <tr>
    <td>トランザクション管理機能</td>
    <td>ロジックのトランザクションをスレッド単位で管理します。利用者はトランザクションに紐づくRDBMS接続などのリソース管理から開放されます。</td>
  </tr>
  <tr>
    <td>基本的なORMapper機能</td>
    <td>JavaBeans形式のEntityオブジェクトと、RDBMSから取得したResultSet、およびシンプルなINSERT文、UPDATE文、DELETE文の紐付けを行います。</br>また、主キー検索によるSELECT、UPDATE、DELETE、およびINSERTはEntityオブジェクトから自動生成をします。</td>
  </tr>
  <tr>
    <td>SQLテンプレート機能</td>
    <td>複雑なSQL文のレンダリングをJava実装から分離した別のファイルからの読み込みを標準とし、PreparedStatementの使用を強制します。
  </tr>
  <tr>
    <td>Producer-Consumerフレームワーク</td>
    <td>マルチスレッドパターンのProducer-Consumerパターンのフレームワークを実装しています。</br>naocoでは、シンプルなProducer-Consumerパターンのみではなく、中間処理を任意にProducerとConsumerの間に挟み込む機能も実装しています。</br>これにより、高度な処理の部品化と再利用化が可能となります。
    </td>
  </tr>
</table>

# naocoの名前について
<p>
naocoの名前については上記の略称のとおりですが、日本人に親しみやすい名称とするため、一般的な女性名としました。<br/>
また、以下の名前の影響を受けています。
</p>
<ul>
<li>「風立ちぬ」のヒロインの菜穂子</li>
<li>2017年のNHK大河ドラマの直虎</li>
<li>その他、小説「菜穂子」や漫画「奈緒子」など、複数作品の名前</li>
</ul>
<p>
2017年7月時点で”naoco”でGoogle検索をすると、キャラクター弁当で著名な方が先頭に出てきます。この方はTwitterのアカウント名をNaocoIsaとされており、作者の本名の苗字と同じ（Isa）ですが、本プロジェクトとは一切関係ありません。<br/>
ですが、NaocoIsa様は2016年に亡くなられたとの情報があり、この場でご冥福をお祈りしいと思います。<br/>
NaocoIsa様のTwitter:<a href="https://twitter.com/NaocoIsa" target="_blank">https://twitter.com/NaocoIsa</a>
</p>
