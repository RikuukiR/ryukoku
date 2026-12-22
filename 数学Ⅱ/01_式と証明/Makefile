# 章フォルダから各節をまとめてビルドする
#   make                  : 各節のプリントを作り直す（既定は教師用）
#   make student          : 生徒用（解答非表示）で作り直す
#   make teacher          : 教師用（解答表示）で作り直す
#   make clean            : 各節の中間ファイルを消す
SECTIONS := $(patsubst %/Makefile,%,$(wildcard */Makefile))

.PHONY: all student teacher clean $(SECTIONS)

all student teacher clean:
	@if [ -z "$(SECTIONS)" ]; then \
	  echo "ビルドする節の Makefile がありません"; \
	  exit 1; \
	fi
	@for d in $(SECTIONS); do \
	  $(MAKE) -C "$$d" $@ || exit $$?; \
	done
