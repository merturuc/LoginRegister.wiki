
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using System;

[Serializable]
public class User
{
    public bool basarili;
    public string hata;
    public string kullanici;
}

public class ArayüzYönetimi : MonoBehaviour {

    public GameObject Mainmenu;
    public GameObject Oyunmenu;
    public GameObject buttonOyunaGiris;
    public GameObject buttonKayıtKarsılastırma;
    public GameObject buttonKayıtol;

    public GameObject fieldKullanıcıAdı;
    public GameObject fieldSifre;
    public GameObject fieldTekrarSifre;

    public Text textSifre;
    public Text textTekrarSifre;
    public Text textKullanıcıAdı;
    public Text KarsılastırmaButonu;
    public Text textGeribildirim;

    WWWForm form;
    public string urlGirisYap = "http://localhost/bilgi/GirisYap.php";
    public string urlKayıtOl = "http://localhost/bilgi/register.php";

    public bool showKayıt = false;
    void Start()
    {
        textGeribildirim.text = "";

        //YöneticiKaynakça refs = GameObject.Find("Yönetici").GetComponent<YöneticiKaynakça>();
        //urlGirisYap = refs.serverAdres + urlGirisYap;                                                 HATAAAAA
        //urlKayıtOl = refs.serverAdres + urlKayıtOl;
        DisplayLoginPanel();


    }

    // Update is called once per frame
    void Update()
    {

    }
    public void DisplayLoginPanel()
    {
        buttonKayıtol.SetActive(false);
        fieldTekrarSifre.SetActive(false);
    }
    public void GirisKarsılastırma()
    {
        if (showKayıt)
        {
            showKayıt = false;
            buttonOyunaGiris.SetActive(true);
            buttonKayıtol.SetActive(false);
            fieldTekrarSifre.SetActive(false);
            KarsılastırmaButonu.text = "Kaydol";
        }
        else
        {
            showKayıt = true;
            buttonOyunaGiris.SetActive(false);
            buttonKayıtol.SetActive(true);
            fieldTekrarSifre.SetActive(true);
            KarsılastırmaButonu.text = "Oturum Aç";
        }
    }
    public void KayıtOl()
    {
        textGeribildirim.text = "Kayıt yapılıyor..";
        StartCoroutine("KayıtOlmaİsteği");
    }
    public void GirisButton()
    {
        textGeribildirim.text = "Giriş Yapılıyor..";
        StartCoroutine(Oturumaçmaİsteği());
    }
    public IEnumerator Oturumaçmaİsteği()
    {
        string username = textKullanıcıAdı.text;
        string password = textSifre.text;

        form = new WWWForm();
        form.AddField("usernamePost", username);
        form.AddField("passwordPost", password);

        WWW w = new WWW(urlGirisYap, form);
        yield return w;

        if (string.IsNullOrEmpty(w.error))
        {
            User oyuncu = JsonUtility.FromJson<User>(w.text);
            if (oyuncu.basarili == true)
            {
                if (oyuncu.hata != "")
                {
                    textGeribildirim.text = oyuncu.hata;
                }
                else
                {
                    textGeribildirim.text = "Giriş başarılı...";
                    //İşlemYürütme(oyuncu);

                }
            }
            else
            {
                textGeribildirim.text = "Kullanıcı adı veya Şifre yanlış...";
            }
            //if (textGeribildirim.text == "Giriş başarılı")
            //{
            //    Mainmenu.SetActive(false);
            //    Oyunmenu.SetActive(true);
            //}
        }
        else
        {
            textGeribildirim.text = "Hata oluştu";
        }

    }
    public IEnumerator KayıtOlmaİsteği()
    {
        string username = textKullanıcıAdı.text;
        string password = textSifre.text;
        string tekrarpassword = textTekrarSifre.text;

        if (password.Length < 8)
        {
            textGeribildirim.text = "Şifre en az 8 haneli olması lazım..";
            yield break;
        }
        if (password != tekrarpassword)
        {
            textGeribildirim.text = "Şifreler uyuşmuyor..";
            yield break;
        }
        form = new WWWForm();
        form.AddField("usernamePost", username);
        form.AddField("passwordPost", password);

        WWW w = new WWW(urlKayıtOl, form);

        yield return w;
        User oyuncu = JsonUtility.FromJson<User>(w.text);
        if (oyuncu.basarili == true)
        {
            if (oyuncu.hata != "")
            {
                textGeribildirim.text = oyuncu.hata;
            }
            else
            {
                textGeribildirim.text = "Kayıt başarılı";
                //İşlemYürütme(oyuncu);
            }
        }
        else
        {
            textGeribildirim.text = "Hata";
        }
    }
    //public void İşlemYürütme(Kullanıcı oyuncu)
    //{
    //    YöneticiKaynakça refs = GameObject.Find("Yönetici").GetComponent<YöneticiKaynakça>();
    //    refs.oyuncu = oyuncu;

    //}
    public void OyunKapa()
    {
        Debug.Log("Oyun Kapandı.");

        Application.Quit();

    }
}
