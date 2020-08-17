# 概要
[glTF](https://github.com/KhronosGroup/glTF/blob/master/specification/2.0/README.md)はフォーマットの一つで、JSON（Javascriptのテキストデータ）によって管理される3Dランタイム（実行時）向けのファイル形式である。
  
# glb
３D作成ツールで出力を対応している他、[UniVRM](https://vrm.dev/docs/univrm/gltf/how_to_create_glb/),([[VRM]])で出力する場合のものの一つにある。
Humanoid形式以外のものを出力する場合はこれを使うことになるだろう。
対応している[[シェーダー]]はStandard もしくは Unlit/Color, Unlit/Texture, Unlit/Transparent, Unlit/Transparent Cutout, UniGLTF/UniUnlitである。ここでは詳しく説明しないが[[シェーダー]]ページで違いに関して記述する。