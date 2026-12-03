# jankenserver

import socket
import json
import threading
import ipaddress

# キャラクター情報読み込み
with open("data/characters.json", "r", encoding="utf-8") as f:
    CHARACTERS = json.load(f)

waiting = []


# JSON送信
def send_json(conn, data):
    message = json.dumps(data, ensure_ascii=False) + "\n"
    conn.sendall(message.encode("utf-8"))


# JSON受信
def recv_json(reader):
    line = reader.readline()

    if not line:
        return None

    return json.loads(line)


# じゃんけん判定
def judge(p1, p2):
    if p1 == p2:
        return 0

    if (p1, p2) in [(1, 2), (2, 3), (3, 1)]:
        return 1

    return 2


# プレイヤー情報作成
def player_status(p1, p2, hp1, hp2):
    return [
        {
            "name": p1["name"],
            "character": p1["character"],
            "hp": hp1,
            "attack": p1["attack"]
        },
        {
            "name": p2["name"],
            "character": p2["character"],
            "hp": hp2,
            "attack": p2["attack"]
        }
    ]


# バトル処理
def battle(player1, player2):
    conn1 = player1["conn"]
    conn2 = player2["conn"]

    reader1 = player1["reader"]
    reader2 = player2["reader"]

    p1 = player1["data"]
    p2 = player2["data"]

    hp1 = p1["hp"]
    hp2 = p2["hp"]

    try:
        send_json(conn1, {"type": "matched"})
        send_json(conn2, {"type": "matched"})

        while hp1 > 0 and hp2 > 0:

            status = {
                "type": "round_start",
                "players": player_status(p1, p2, hp1, hp2)
            }

            send_json(conn1, status)
            send_json(conn2, status)

            # 両者の手を受信
            hand1_data = recv_json(reader1)
            hand2_data = recv_json(reader2)

            if hand1_data is None or hand2_data is None:
                break

            hand1 = hand1_data.get("hand")
            hand2 = hand2_data.get("hand")

            if type(hand1) is not int or hand1 not in (1, 2, 3):
                break

            if type(hand2) is not int or hand2 not in (1, 2, 3):
                break

            result = judge(hand1, hand2)

            damage = 0
            message = "あいこ！"

            if result == 1:
                damage = p1["attack"]
                hp2 = max(0, hp2 - damage)
                message = p1["name"] + "の攻撃！"

            elif result == 2:
                damage = p2["attack"]
                hp1 = max(0, hp1 - damage)
                message = p2["name"] + "の攻撃！"

            # バトル結果
            result_data = {
                "type": "round_result",
                "message": message,
                "damage": damage,
                "players": player_status(p1, p2, hp1, hp2)
            }

            send_json(conn1, result_data)
            send_json(conn2, result_data)

        if hp1 <= 0:
            winner = p2["name"]
        elif hp2 <= 0:
            winner = p1["name"]
        else:
            winner = None

        send_json(conn1, {
            "type": "game_over",
            "winner": winner
        })

        send_json(conn2, {
            "type": "game_over",
            "winner": winner
        })

    except (ConnectionError, OSError, json.JSONDecodeError):
        print("対戦中に切断されました")

    finally:
        reader1.close()
        reader2.close()
        conn1.close()
        conn2.close()

        print("対戦終了。次の対戦を待ちます。")


# クライアント登録
def handle_client(conn, addr):
    reader = conn.makefile("r", encoding="utf-8")

    try:
        data = recv_json(reader)

        if data is None:
            raise ValueError("データがありません")

        name = data.get("name")
        char_id = str(data.get("character_id"))

        if not isinstance(name, str) or not name.strip():
            raise ValueError("名前が不正です")

        if char_id not in CHARACTERS:
            raise ValueError("キャラクターIDが不正です")

        character = CHARACTERS[char_id]

        player_data = {
            "name": name.strip(),
            "character": character["name"],
            "hp": character["hp"],
            "attack": character["attack"]
        }

        player = {
            "conn": conn,
            "reader": reader,
            "data": player_data
        }

        waiting.append(player)

        print(name, "が待機中")

        # 2人そろったら対戦開始
        if len(waiting) >= 2:
            player1 = waiting.pop(0)
            player2 = waiting.pop(0)

            print(
                player1["data"]["name"],
                "VS",
                player2["data"]["name"]
            )

            threading.Thread(
                target=battle,
                args=(player1, player2),
                daemon=True
            ).start()

    except (
        ConnectionError,
        OSError,
        ValueError,
        json.JSONDecodeError
    ):
        reader.close()
        conn.close()
        print("接続登録に失敗しました")


# メイン処理
def main():
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

    server.setsockopt(
        socket.SOL_SOCKET,
        socket.SO_REUSEADDR,
        1
    )

    # サーバー設定
    server.bind(("192.168.1.10", 50000))
    server.listen()

    print("サーバー起動")
    print("待受中...")

    while True:
        conn, addr = server.accept()

        # 許可ネットワークを直接判定
        if ipaddress.ip_address(addr[0]) not in ipaddress.ip_network("192.168.1.0/24"):
            print("接続拒否:", addr[0])
            conn.close()
            continue

        print("接続許可:", addr[0])

        threading.Thread(
            target=handle_client,
            args=(conn, addr),
            daemon=True
        ).start()


if __name__ == "__main__":
    main()





#client

import socket
import json

# サーバー接続設定
HOST = "192.168.1.10"
PORT = 50000


def send_json(conn, data):
    message = json.dumps(data, ensure_ascii=False) + "\n"
    conn.sendall(message.encode("utf-8"))


def recv_json(reader):
    line = reader.readline()

    if not line:
        return None

    return json.loads(line)


# プレイヤー情報表示
def show_players(players):
    print("\n" + "=" * 45)

    for player in players:
        print("【" + player["name"] + "】")
        print("キャラクター:", player["character"])
        print("HP:", player["hp"])
        print("攻撃力:", player["attack"])
        print("-" * 25)

    print("=" * 45)


def main():
    client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

    try:
        client.connect((HOST, PORT))

        reader = client.makefile("r", encoding="utf-8")

        print("じゃんけんバトル")

        name = input("プレイヤー名：")

        print("\nキャラクター選択")
        print("1：カブトムシ")
        print("2：ノコギリクワガタ")
        print("3：ヘラクレスオオカブト")

        char_id = input("番号：")

        if char_id not in ("1", "2", "3"):
            print("番号が不正です")
            reader.close()
            return

        # 登録情報送信
        send_json(client, {
            "name": name,
            "character_id": char_id
        })

        print("\n対戦相手を待っています...")

        while True:
            data = recv_json(reader)

            if data is None:
                break

            msg_type = data.get("type")

            if msg_type == "matched":
                print("\n対戦相手が見つかりました！")

            elif msg_type == "round_start":
                show_players(data["players"])

                print("\nじゃんけん！")
                print("1：グー")
                print("2：チョキ")
                print("3：パー")

                while True:
                    try:
                        hand = int(input("手を選択："))

                        if hand in (1, 2, 3):
                            break

                        print("1～3を入力してください")

                    except ValueError:
                        print("数字を入力してください")

                send_json(client, {
                    "hand": hand
                })

            elif msg_type == "round_result":
                print("\n【バトル結果】")
                print(data["message"])
                print("ダメージ:", data["damage"])

                show_players(data["players"])

            elif msg_type == "game_over":
                print("\nゲーム終了！")

                if data["winner"] is not None:
                    print("勝者:", data["winner"])
                else:
                    print("対戦が中断されました")

                break

        reader.close()

    except (ConnectionError, OSError, json.JSONDecodeError):
        print("サーバーとの接続が切れました")

    finally:
        client.close()
        print("クライアント終了")


if __name__ == "__main__":
    main()

#json

{
    "1": {
        "name": "カブトムシ",
        "hp": 100,
        "attack": 30
    },
    "2": {
        "name": "ノコギリクワガタ",
        "hp": 100,
        "attack": 35
    },
    "3": {
        "name": "ヘラクレスオオカブト",
        "hp": 100,
        "attack": 40
    }
}

