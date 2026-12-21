# Kawa VPN 0.5.5 local builds

The base is Kawa 0.4.40. See SOURCE-ORIGIN.json for selected KAWARAY changes.
Windows uses Xray v26.10.21. Android retains libXray v26.10.21.
Use Python 3, Rust stable MSVC x64, NSIS, Git Bash, JDK 21 and Android SDK 37.0.
Supply external KAWA_ANDROID_KEYSTORE and KAWA_ANDROID_PASSWORD_FILE for release signing.

~~~powershell
$env:KAWA_BUILD='kawa-0.5.5-local.1'
cargo test --locked --release --target x86_64-pc-windows-msvc -p kawaray-core -p kawaray-gui -p kawaray-helper --no-fail-fast
cargo build --locked --release --target x86_64-pc-windows-msvc -p kawaray-gui -p kawaray-helper
# Git Bash with python3 and makensis on PATH
bash packaging/windows/build.sh x64
python android/tools/fetch-dependencies.py
python tools/make-source-archive.py --version 0.5.5 --output android/app/src/main/assets/source.zip
cd android
.\gradlew.bat --daemon --max-workers=3 :domain:test :app:assembleRelease
~~~
